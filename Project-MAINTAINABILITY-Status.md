## Introduction
JabRef is an open source bibliography reference manager. It is a desktop application and works equally on Windows, Linux, and MacOS. It is available free of charge and is actively developed.
JabRef has been around since 2003 and is well documented.
We chose JabRef because it's a free and open-source project that tens of thousands of scientists use every day.


## Maintenance
As a part of the software life cycle, maintenance is the most expensive phase. It is estimated that maintenance covers about two thirds of the total cost of developing software.
Most of the maintenance is in fact enhancing the existing product during perfective maintenance, which is similarly close to developing software from scratch with one important distinction: the maintainers probably are not the people who originally developed the software.
Therefore, we invested a great amount of our time in trying to understand the whole system and the intention of the original programmer, which is the most difficult task in software maintenance. Our team estimated that we spend approximately 50 – 60% of our time on analyzing and comprehending the software. Furthermore, to execute any type of maintenance it is vital to understand the system. 

## Maintainability
As maintainability is about trying to make maintenance as easy and cheap as possible. First, the software design should be as easy to understand as possible and second, it should be as easy to modify as possible. It would appear, though, that understandability is a prerequisite for any type of maintenance. It should be noted that whatever kind of maintenance is being performed, the skill level of the maintainers is a major factor. Having said that, and as we were not familiar with the program, we started to look at JabRef guidelines to contribute and then we pulled the code by forking the JabRef repository (https://github.com/catarinagomespt/jabref).

## Analysis and evaluation
We followed a step-by-step walk-through on how to set-up our workspace, and check the JabRef guidelines:
* To compile JabRef from source, we need a Java Development Kit 14 and JAVA_HOME pointing to JDK.
* To run it, we have to execute a gradle run.
* To start development, we used IntelliJ IDEA, import the project via a Gradle Import by pointing at the build.gradle.

Then, we chose two issues labeled “good first issue” to start as a collaborative process. 
We followed a iterative process to tackle the selected issues:
The first iteration was mainly focused on understandability, we analyzed and evaluated the code in order to plan the necessary changes. 
The second iteration brought changes to the software. After making the changes, it was sufficient to locally only run the associated test for the classes we changed, in order to verify if our modifications didn’t cause undesired problems in the existing functionality.
## Discussion
Then we submitted a pull request to get feedback from the team members and collaborators. We discussed improvements with the team, and we waited to merge once the developers approved our implementation.
We consider the effort mostly successful. The basic method used was to examine the software system thoroughly while reading the advice of the expert authors and attempting to apply them in practice. The method was very  successful and the most difficult part was to identify existing classes to avoid duplicate code. Also, following and satisfying all  the different suggestions, indecision’s  and contradictions of some long time team members and collaborators of the project made the process painful and lead to constant rework before the merge.

## Quality level of knowledge artifacts in Likert scale
### Documentation (4/5):
The application has been around for a few years so its documentation is already large, but it is superficial and generic, not going into the detail of each implementation. Furthermore, in our opinion, the documentation is not well structured, making it hard to find what we were searching for.

However, it has a very good explanatory video that helped us in the initial phase to run the program. The guidelines page on how to start to contribute was also a very helpful resource:
* https://devdocs.jabref.org/contributing

Dev docs (https://devdocs.jabref.org/) and code helpers (https://www.codetriage.com/jabref/jabref)

* Code Howtos: tips and tricks for coders: https://devdocs.jabref.org/getting-into-the-code/code-howtos
* Quick overview on the architecture needed Look at jabRef high-level documentation: https://devdocs.jabref.org/getting-into-the-code/high-level-documentation
* Documentation about the architecture with a quick overview: https://devdocs.jabref.org/adr

Explanatory video how to run application:
* https://www.youtube.com/watch?v=JkFVJ6p0urw

## Source-code (4/ 5):
At first, it was not easy to understand the structure of the code due to the complexity of the framework used, but the team members and collaborators were always available to help. Each change requires the creation of tests that cover the modification made. Whenever we added a library or did major code rewrites, JabRef collaborators always asked to document our decision. JabRef is a project that is concerned about code quality and coverage, whose main contributors focusing on monitoring the general source code using 3 tools:
* **Codacy** is a hosted service to monitor code quality. It thereby combines the results of available open source code quality checkers such as Checkstyle or PMD. The code quality analysis for JabRef is available at https://app.codacy.com/gh/JabRef/jabref/dashboard.
* **Codecov** is a solution to check code coverage of test cases. The code coverage metrics for JabRef are available at https://codecov.io/github/JabRef/jabref.
* **Teamscale** is a popular German product analyzing code quality. The analysis results are available at https://demo.teamscale.com/findings.html#/jabref/?.

## Community Support (4/ 5):
In addition to being well documented and with collaborators always eager to help, JabRef has several other supporting resources within the community that help beginner contributors:
* FAQ page help us with frequently asked questions: https://docs.jabref.org/faqgeneral
* Community forum: https://discourse.jabref.org
* Chat to developers: https://gitter.im/JabRef/jabref
* Blog: https://blog.jabref.org/

## Approval Process (3/ 5):
As It was said before, the approval process was painful and complex because the issues lacked a clear definition, which made the approval of our solution very confusing and time-consuming.
The main contributors' understanding of the first issue we tackled changed constantly, which made the team follow different directions without a clear goal. In fact, the solution was implemented and the issue was closed, and the main contributors team decided to open a discussion to define what would be a good solution for that kind of problem. 
The other issue was completely closed and the solution was merged to the JabRef main repository, despite having the same situation of lack of a clear definition of the problem to solve.  
On the positive aspect, the JabRef team was always present to help, providing us information and examples about the issue and the code structure to solve the problems. 
