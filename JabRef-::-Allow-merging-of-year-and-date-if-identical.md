# JabRef: Allow merging of year and date if identical ([#6624](https://github.com/JabRef/jabref/issues/6224))
7th May 2020

## Context
JabRef allows to keep the list of bibliographic reference entries organized and clean. The entries cleanup means to execute some actions in order to convert, reformat and normalize values as document identification, description and also the date fields. 
As It was already mentioned before, the application supports bibtex and biblatex file formats which are used to describe and process lists of references, mostly in conjunction with LaTeX documents. JabRef keeps the data on bibliographic references using its own data structure based on Bibtext that allows to convert into Bibtext and Bilatex standards. One important feature related to reference cleanup is to deal with the format conversion and allowing the compatibility with these widely used reference formats.

![](https://i.imgur.com/SmJOSFV.png)


## The Issue

The issue is related to the reference data format, which can be Bibtex or Biblatex. These formats should follow the specification standards. Biblatex uses the date field and not year and month field like in Bibtex. JabRef therefore treats the year and month fields as alias to allow the conversion into Biblatex and Bibtex formats.
The cleanup entries option menu in JabRef allows to merge the year and month field into date and additionally remove the fields afterward. However, the author of the issue identified the following situation: if the reference entry contains the fields date, month and year which refer to the identical date, the application should keep the field date and remove the fields year and month, but that was not the existing behavior.

![](https://i.imgur.com/oqHVFz1.png)


In order to identify the issue clearly, the author of the issue provided the description and an example of the reference entry in BibLatex format, as shown in the specification above. It is possible to see the fields **date, month and year within the values:   date = {2016-01}, month = jan, year = {2016}.**

```java
@Article{morgenthal2016Concretehingesandintegralbridgepiers,
  author       = {Morgenthal, Guido and Olney, Peter},
  title        = {Concrete hinges and integral bridge piers},
  year         = {2016},
  month        = jan,
  number       = {1},
  pages        = {06015005},
  volume       = {21},
  date         = {2016-01},
  doi          = {10.1061/(ASCE)BE.1943-5592.0000783},
  file         = {:Shared/Literatur Betongelenke/Morgenthal_2015_Concrete Hinges and Integral Bridge Piers.pdf:PDF},
  groups       = {FEMPaper, Betongelenke},
  journaltitle = {Journal of Bridge Engineering},
  keywords     = {rank3},
  owner        = {jkalliau},
  publisher    = {American Society of Civil Engineers},
  ranking      = {rank3},
  timestamp    = {2020-03-26},
}
```


A screenshot was also provided to help  in the identification of the steps needed to replicate the behavior, as shown in the figure below. It is possible to see the screen of cleanup entries. In this screen, there is an option called "convert to biblatex format", which allows to trigger the method that needs to be changed. 

![](https://i.imgur.com/p29t3EH.png)

![](https://i.imgur.com/MDwzMYy.png)


The author of the issue also provided further information about the expected behavior of the date conversion. In the specification below, it is possible to see the data structure of the element, following the BibLatex standard, because It clearly shows which are the fields of the date conversion. 

According to the example below, if the reference entry has the fields year and month, the values of these fields should be merged and then saved into a new field called date. 
Input entry before the cleanup:

```java
@Article{bibtexkey,
  year         = {2020},
  month        = may,
}

Output entry after the cleanup:
@Article{bibtexkey,
  date         = {2020-05},
}
```


The user noticed the following result after the entry cleanup. The three fields were kept: year, month, date.

```java
@Article{bibtexkey,
  year         = {2020},
  month        = may,
  date         = {2020-05},
}
```


## Requirements
The cleanup entries option should have the following behavior when converting to biblatex format: 
* Merge the month and year values and save on field date.
* Remove the month and year fields; 


There are some situations to be aware of:
* If the field date is empty and the fields year and month are filled, the program should create a new date as a result of the merge of the year and month values, save it and clear the fields year and month.
* If the fields date, year, month are not empty and the values of the field date is not the same of the merge of the year and month values, the field date should not be overwritten and the  fields year and month should not be cleared.


Before deleting the fields month and year, the program must do the following validations to avoid inconsistency:
* The date field is filled;
* The month and year are not empty;
* The year field is equal to the year of date field;
* The month field is equal to the month of date field.


At the end, we also did some tests to verify all test cases scenarios.
The criteria that the feature must meet in order to be accepted by the user were detailedly defined, avoiding unexpected results at the end of a development stage and ensuring that all users were satisfied with the final result.

**Acceptance Criteria 1:**
* If the month + year fields are equal to the month + year in the date field, the application must clear the month and the year.
 **Input:**
 date = "2020-05"
 month = "05"
 year = "2020"
**Output:**
 date = "2020-05"
 month = ""
 year = ""
 
**Acceptance Criteria 2:**
* If the month field is different from the month in the date field, the application must do nothing
 **Input:**
 date = "2020-05"
 month = "04"
 year = "2020"
 **Output:**
 date = "2020-05"
 month = "04"
 year = "2020"
 
**Acceptance Criteria 3:**
* If the year field is different from the year in the date field, the application must do nothing
 **Input:**
 date = "2020-05"
 month = "05"
 year = "2019"
 **Output:**
 date = "2020-05"
 month = "05"
 year = "2019"
 
**Acceptance Criteria 4:**
* If the date field is empty, the application must set the date field with the year and the month values and then clear the month and year fields.
 **Input:**
 date = ""
 month = "05"
 year = "2020"
 **Output:**
 date = "2020-05"
 month = ""
 year = ""


## Solution
In order to solve the issue, we performed a thorough code understanding to identify which are the necessary classes to change. According to the project development orientations, It was necessary to implement the solution, create or update the unit tests and update the code documentation (JavaDocs).

## Source code files
The source files modified on this issue were:
* new validations were added to the fields date, year and month:
    * ConvertToBiblatexCleanup.java
* The Date class was modified. The Date class is a specific class of the JabRef project to deal with Date issues as conversion and validation:
    * Date.java
* New tests were added in order verify the changes:
    * ConvertToBiblatexCleanupTest.java
* The CHANGELOG.md file was updated with our issue
    * CHANGELOG.md

## Fix source code
### ConvertToBiblatexCleanup.java
JabRef uses design patterns when applicable. All the cleanup actions are kept in their separated classes in order to encapsulate and promote the smart reuse of the code. In this case, the class that deals with the conversion of BibLatex format is called **ConvertToBiblatexCleanup**.
The changes were made from line 44 to line 55, We modified the conditional clauses that contain the main implementation of the solution.  In the source code below, we show some details of the implemented changes.

![](https://i.imgur.com/mIw41K0.png)

![](https://i.imgur.com/PCLqxZ7.png)


In the else clause, we firstly check if the date is not empty, and then we create variables to do the comparison: **newdate** and **checkdate**. These variables are compared: If the variable **newdate** (date in bibtext entry format) is equal to **checkdate** (merge of year and month of the bibtext entry format), then the fields year and month are removed.

```java
if (StringUtil.isBlank(entry.getField(StandardField.DATE))) {
   entry.getFieldOrAlias(StandardField.DATE).ifPresent(newDate -> {
       entry.setField(StandardField.DATE, newDate).ifPresent(changes::add);
       entry.clearField(StandardField.YEAR).ifPresent(changes::add);
       entry.clearField(StandardField.MONTH).ifPresent(changes::add);
   });
} else {
   // If the year from date field is filled and equal to year it should be removed the year field
   entry.getFieldOrAlias(StandardField.DATE).ifPresent(date -> {
       Optional<Date> newDate = Date.parse(date);
       Optional<Date> checkDate = Date.parse(entry.getFieldOrAlias(StandardField.YEAR),
               entry.getFieldOrAlias(StandardField.MONTH), Optional.empty());

       if (checkDate.equals(newDate)) {
           entry.clearField(StandardField.YEAR).ifPresent(changes::add);
           entry.clearField(StandardField.MONTH).ifPresent(changes::add);
       }
   });
}

```

### Date.java

It was necessary to change the class Date in order to allow the conversion considering the following date pattern: month in 3 letters and the year in 4 digits (MMM, yyyy), for instance: "**jan, 2020**". In the source code below, it is shown the changes on lines 54 and 55 in the file **Date.java**.

![](https://i.imgur.com/HiODwEw.png)



In the source code below, it is shown that the specific pattern ("MMM, uuuu") was added into the list variable for the patterns (**formatStrings**).

```java
/**
* Try to parse the following formats
*  - "M/y" (covers 9/15, 9/2015, and 09/2015)
*  - "MMMM (dd), yyyy" (covers September 1, 2015 and September, 2015)
*  - "yyyy-MM-dd" (covers 2009-1-15)
*  - "dd-MM-yyyy" (covers 15-1-2009)
*  - "d.M.uuuu" (covers 15.1.2015)
*  - "uuuu.M.d" (covers 2015.1.15)
*  - "MMM, uuuu" (covers Jan, 2020)
* The code is essentially taken from http://stackoverflow.com/questions/4024544/how-to-parse-dates-in-multiple-formats-using-simpledateformat.
*/
public static Optional<Date> parse(String dateString) {
   Objects.requireNonNull(dateString);
   List<String> formatStrings = Arrays.asList(
           "uuuu-M-d",
           "uuuu-M",
           "d-M-uuuu",
           "M-uuuu",
           "M/uu",
           "M/uuuu",
           "MMMM d, uuuu",
           "MMMM, uuuu",
           "d.M.uuuu",
           "uuuu.M.d", "uuuu",
           "MMM, uuuu");

   for (String formatString : formatStrings) {
       try {
           TemporalAccessor parsedDate = DateTimeFormatter.ofPattern(formatString).parse(dateString);
           return Optional.of(new Date(parsedDate));
       } catch (DateTimeParseException ignored) {
           // Ignored
       }
   }
```




### ConvertToBiblatexCleanupTest.java

In order to ensure that the changes would not cause fails in the execution, It was necessary to update and create tests using the test framework JUnit. In the source code below, the updates performed are presented in green.

![](https://i.imgur.com/C7jSies.png)

![](https://i.imgur.com/2Lm5wBY.png)

![](https://i.imgur.com/bSDNZ6s.png)


The first test, as shown in the source code below, was to verify if the application receives an entry with the field date empty, but the fields year and month filled (year: 2011 and month: jan). It should create a new field date with the result of the merge, in this case "2011-01".

```java
@Test
public void cleanupMovesYearMonthToDate() {
   BibEntry entry = new BibEntry();
   entry.setField(StandardField.YEAR, "2011");
   entry.setField(StandardField.MONTH, "#jan#");

   worker.cleanup(entry);

   assertEquals(Optional.empty(), entry.getField(StandardField.YEAR));
   assertEquals(Optional.empty(), entry.getField(StandardField.MONTH));
   assertEquals(Optional.of("2011-01"), entry.getField(StandardField.DATE));
}
```



The second test, as shown in the source code below,  was to verify if the application receives an entry with the field date filled ("2012-01"), but the fields year and month are filled, and the field year is different from the year of the date field (year: 2011 and month: jan). The application should do nothing and keep as it is.


```java
@Test
public void cleanupWithDateAlreadyPresentAndDifferentFromYearDoesNothing() {
   BibEntry entry = new BibEntry();
   entry.setField(StandardField.YEAR, "2011");
   entry.setField(StandardField.MONTH, "#jan#");
   entry.setField(StandardField.DATE, "2012-01");

   worker.cleanup(entry);

   assertEquals(Optional.of("2011"), entry.getField(StandardField.YEAR));
   assertEquals(Optional.of("#jan#"), entry.getField(StandardField.MONTH));
   assertEquals(Optional.of("2012-01"), entry.getField(StandardField.DATE));
}
```



The third test, as shown in the source code below,  was to verify if the application receives an entry with the field date filled ("2011-02"), but the fields year and month are filled, and the field month is different from the month of the date field (year: 2011 and month: 01). The application should do nothing and keep as it is.


```java
@Test
public void cleanupWithDateAlreadyPresentAndDifferentFromMonthDoesNothing() {
   BibEntry entry = new BibEntry();
   entry.setField(StandardField.YEAR, "2011");
   entry.setField(StandardField.MONTH, "#jan#");
   entry.setField(StandardField.DATE, "2011-02");

   worker.cleanup(entry);

   assertEquals(Optional.of("2011"), entry.getField(StandardField.YEAR));
   assertEquals(Optional.of("#jan#"), entry.getField(StandardField.MONTH));
   assertEquals(Optional.of("2011-02"), entry.getField(StandardField.DATE));
}
```



The fourth test, as shown in the source code below,  was to verify if the application receives an entry with the field date empty and the fields year and month also empty. The application should do nothing and keep as it is.

```java
@Test
public void cleanupWithEmptyDateDoesNothing() {
   BibEntry entry = new BibEntry();
   entry.setField(StandardField.YEAR, "");
   entry.setField(StandardField.MONTH, "");
   entry.setField(StandardField.DATE, "");

   worker.cleanup(entry);

   assertEquals(Optional.empty(), entry.getField(StandardField.YEAR));
   assertEquals(Optional.empty(), entry.getField(StandardField.MONTH));
   assertEquals(Optional.empty(), entry.getField(StandardField.DATE));
}
```




The fifth test, as shown in the source code below, was to verify if the application receives an entry with the field date filled ("2011-01"), and the fields year and month are filled with corresponding same value (year: 2011, month: jan). The application should do nothing and keep as it is.


```java
@Test
public void cleanupWithDateAlreadyPresentAndEqualsToYearAndMonth() {
   BibEntry entry = new BibEntry();
   entry.setField(StandardField.YEAR, "2011");
   entry.setField(StandardField.MONTH, "#jan#");
   entry.setField(StandardField.DATE, "2011-01");

   worker.cleanup(entry);

   assertEquals(Optional.empty(), entry.getField(StandardField.YEAR));
   assertEquals(Optional.empty(), entry.getField(StandardField.MONTH));
   assertEquals(Optional.of("2011-01"), entry.getField(StandardField.DATE));
}
```

The project already contains classes that support many basic operations, as retrieving reference entry and validation, thus It was necessary to identify the correct classes with help of the main contributors and managers. This also reduces the amount of code and keep the project easy to maintain.


## Submit the fix

![](https://i.imgur.com/CHhxFvh.png)


A pull request ([#6434](https://github.com/JabRef/jabref/pull/6434)) was submitted on the JabRef project’s GitHub and It was merged. 
Closing the issue was an extenuante and struggling process due to the lack of definition of what was intended at the beginning. Initially, we asked the author of the issue for a better explanation of the issue, who was promptly willing to help us. 
Despite the definition of the issue’s acceptance criteria, the feedback we received was inaccurate and sometimes confusing. Each contributor was adding his contribution and adding more criteria to what was initially established.
In the code review we were asked for some corrections and some contributors pointed out some paths due to our lack of knowledge of the existing code (specific architecture, use of design patterns, and business rules).
JabRef reviewers suggested a class that allowed us to simplify the code we had developed. Not that our code was poorly implemented and did not comply with the requirements, but it became easier to interpret, and It could reuse the specific classes that provided the necessary methods to solve the issue.
As a positive aspect, any request for clarification was answered quickly, perhaps because it was a recent issue. The help of Jabref collaborators was also quick and after just one week we were able to close our issue according to the defined requirements.

![](https://i.imgur.com/E7Ibqvk.png)

![](https://i.imgur.com/PBi4vhJ.png)


### Download build master version:

![](https://i.imgur.com/5OJir4h.png)


