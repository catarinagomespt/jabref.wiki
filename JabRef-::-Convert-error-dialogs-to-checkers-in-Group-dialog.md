# JabRef: Convert error dialogs to checkers in Group dialog ([#6621](https://github.com/JabRef/jabref/issues/6221))
1st May 2020

## Context

As a bibliographic reference manager, JabRef allows to organize the reference sources in groups. Thus, It is possible to have groups regarding specific subjects or projects in order for  users to access the references and easily select one.
The validation of mandatory fields is a common practice in many applications, in order to assure data consistency according to the business rules implemented in the software.
Some functionalities of JabRef have different ways of performing the mandatory field validation. The module for reference group management shows the validation messages saying that the field is mandatory. The module for shared database connection, which allows storing references in a Relational Database Management System (RDBMS), does the validation of mandatory fields by enabling or disabling  the "Connect" button, which is the button to perform the main action of the form, also called dialog in this project. 
In the issue [#6221](https://github.com/JabRef/jabref/issues/6221), the main contributors of JabRef asked to change the behavior of the mandatory field validation in the feature for adding new reference group, and keep the consistency with the validation behavior already implemented in the module for managing the database connections.


## The Issue
The Add Subgroup dialog did not have the validation for mandatory fields according to the new behavior that was already implemented in other modules.
The objective of this issue was to change the behavior of the mandatory field validation in the feature "Add subgroup". The behavior consists in disabling the main action button (Ok)  of the dialog until all the mandatory fields have been filled, and not showing an error message if the validation does not pass. 
According to the issue author, the validation behavior in the functionality "Add subgroup" should follow the same validation behavior of the functionality "Connect to shared database", in order not to show the error messages about mandatory fields, but just enabling or disabling the action button if the mandatory fields are filled or not.

![](https://i.imgur.com/a17gUb9.png)



## Requirements
In order to add a subgroup, the code must comply with the following validations already existing in the other dialogues in the JabRef application:
* The mandatory field should be marked with a red marker at the top that indicates this field should be filled in order to perform the action.
* The mandatory field should indicate if It does not pass the validation, by showing a red exclamation mark at the bottom.  
* The action button (OK) should be disabled if the field does not pass the validation of the mandatory field.

As an example of the desired behavior, the issue author provides the screenshot of the functionality "Connect to a shared database"  in the description.

![](https://i.imgur.com/yqF1Juo.png)


According to the issue author, the application should not show any error messages, instead It should disable the action button, in this case the ok button, until all required fields are set. A popup dialog as a result of the validation is unnecessary.

## The Original Behavior 
In this section, we will describe the original behavior of the Add subgroup functionality before the changes made to solve the issue. 
1- When the user opens the Add subgroup dialog, the ok button is disabled.

![](https://i.imgur.com/Y2E9WEc.png)



2. If the user provides a value to the field, the application shows a red marker at the top of the field. At this moment, the application checks the mandatory field and other validation rules, for instance, checking if the group name already exists in the list of groups.

![](https://i.imgur.com/jKxEMbD.png)



The application shows an error message when the user clicks on the OK button and there is no value in the Name field. 

![](https://i.imgur.com/1RsDEZ8.png)


## Solution 
In order to explain the solution, we will present some screenshots and the related source code of the new implemented behavior. The solution consists in the following changes: Disable the OK Button and Enable the Mandatory Field Validation. 

## Disable the OK Button

When a user opens the dialogue form to add the subgroup, the application has shown the button OK enabled, but in order to create the desired experience, this button should appear disabled on the screen startup, and if mandatory field validation passes, the button OK is then enabled, so the user can click on it to save the data.
The figure below shows the OK button enabled while there is no value in the field Name.

![](https://i.imgur.com/8YieWh9.png)


In the source code below, It is shown the following instruction which disables the button OK on the startup screen:  
```java
getDialogPane().lookupButton(ButtonType.OK).setDisable(true);
```

Once the button is disabled, It will only be enabled if the validation passes.

``` java
public GroupDialogView(DialogService dialogService, BibDatabaseContext currentDatabase, PreferencesService preferencesService, AbstractGroup editedGroup) {
   viewModel = new GroupDialogViewModel(dialogService, currentDatabase, preferencesService, editedGroup);

   ViewLoader.view(this)
             .load()
             .setAsDialogPane(this);

   if (editedGroup == null) {
       this.setTitle(Localization.lang("Add subgroup"));
   } else {
       this.setTitle(Localization.lang("Edit group") + " " + editedGroup.getName());
   }

   setResultConverter(viewModel::resultConverter);
   getDialogPane().getButtonTypes().setAll(ButtonType.OK, ButtonType.CANCEL);

   final Button confirmDialogButton = (Button) getDialogPane().lookupButton(ButtonType.OK);
   // handle validation before closing dialog and calling resultConverter
   confirmDialogButton.addEventFilter(ActionEvent.ACTION, viewModel::validationHandler);
   getDialogPane().lookupButton(ButtonType.OK).setDisable(true);
}
```

In the figure below, It is shown that the button Ok appears disabled on the startup screen.

![](https://i.imgur.com/Y2E9WEc.png)

## Enable the Mandatory Field Validation

The application JabRef contains many methods and classes that provide service to the other classes, working as an integrated solution and providing what feels like an internal framework to develop the application with consistency and less effort. In this case, It was necessary to use the pre-existing mechanism of the application to validate a mandatory field and not develop a specific solution for this issue. Thus, It was necessary to understand the code and identify the classes and methods to use.
The source file modified on this issue was:
* Added validations to name field in the group dialog:
    * src/main/java/org/jabref/gui/groups/**GroupDialogView.java**

In the figure below, It is possible to see that the content of the  line 137 was replaced by the very similar calling  of the same method, but this time set the 3rd parameter which indicates a required field. In this case this parameter was set to true (required field).

![](https://i.imgur.com/uSR9pNJ.png)



In the source code below, It is shown the validation defined on the startup method. The following line allows to enable the mandatory field validation: 

```java
validationVisualizer.initVisualization(viewModel.nameValidationStatus(), nameField, true);
```



The JabRef validation mechanism supports other kind of validations as shown in the figure below, for instance: sameNameValidationStatus, which allows checking if the name of the new group is the same of previous groups saved (avoiding duplicates)  in the application.

```java
@FXML
public void initialize() {
 . . .
Platform.runLater(() -> {
   validationVisualizer.initVisualization(viewModel.nameValidationStatus(), nameField, true);
validationVisualizer.initVisualization(viewModel.nameContainsDelimiterValidationStatus(), nameField, false);
 validationVisualizer.initVisualization(viewModel.sameNameValidationStatus(), nameField);
   validationVisualizer.initVisualization(viewModel.searchRegexValidationStatus(), searchGroupSearchTerm);
validationVisualizer.initVisualization(viewModel.searchSearchTermEmptyValidationStatus(), searchGroupSearchTerm); validationVisualizer.initVisualization(viewModel.keywordRegexValidationStatus(), keywordGroupSearchTerm); validationVisualizer.initVisualization(viewModel.keywordSearchTermEmptyValidationStatus(), keywordGroupSearchTerm);
validationVisualizer.initVisualization(viewModel.keywordFieldEmptyValidationStatus(), keywordGroupSearchField);
   nameField.requestFocus();
});

. . .
} 
```



It can be noticed that the field has two red marks. The one at the top of the field indicates that the field is mandatory and the other one at the bottom indicates that the value of the field does not satisfy the validation at the moment. Once the validation is satisfied, the red exclamation mark disappears and the button OK is enabled, as shown in the figure below.

![](https://i.imgur.com/uFoZlG5.png)


## Submit the fix

![](https://i.imgur.com/rAJvKXz.png)



A pull request **([#6418](https://github.com/JabRef/jabref/pull/6418))** was submitted on the JabRef project’s GitHub but the maintainers did not merge it, justifying that the challenge of this issue was to understand the issue. 
In our opinion the issue was closed due to the indecisiveness of the JabRef maintainers as to the direction to follow regarding the implementation. They decided to start a new discussion on the way forward regarding the validation coherence of the fields in the application.
Emphasizing that the actual implementation contradicts the typical UX patterns and the mandatory and optional fields should be distinguished somehow, but not by an error marker.
Since we followed the initial task’s indications and examples, we feel that our work has been completed according to the initial guidelines.
