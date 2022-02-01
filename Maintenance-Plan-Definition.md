# MEETING #1 (28/01/2022)

190 minutes meeting for defining the maintenance plan after adding the plugins and analysers. In this page, it can be found the decisions made by the group.

**BUSINESS OF THE DAY**

    1. Add plugins and analysers. Maintenance Plan Definition Report

    2. Initial situation

    3. Exploratory analysis of changes

    4. Priority Criteria for changes

    5. Feasibility analysis of changes

    6. Assignments of tasks to developers

    7. Change Plan approval and start/end dates

***

## 1. Add plugins and analysers. Maintenance Plan Definition Report

To perform the maintenance plan, we decided to include some quality plugins and analysers so as to be able to see the different errors that we had in the initial project. The extra plugins we introduced for the maintenance are:

* **PMD**: it will allow us to perform the verification of coding rules, to see whether they are met or not.

* **CPD**: it will allow us to check whether we have some duplicated code or not.

* **FindBugs**: it will allow us to scan for potential bugs in the project, so as to eliminate them.

* **CheckStyle**: it will allow us to see if coding style conventions (syntax, javadocs…) are met in the project or not.

The objective is to improve the project based on the analysis that we will perform on the results provided by the plugins after running maven site:site. For that reason, we will need to create a “Diagnostic Report” (to understand the initial situation and possible solutions).

The first thing we need to do is to create a diagnostic report. The main goal here is to understand what can be improved and how it could be improved. In order to do so, we need to understand the errors that we have in the already developed project.

## 2. Initial situation

After running the analysis of the plugins that we introduced in the pom, we obtained the following results:

* **PMD**: found no problems.

* *CPD**: found no problems.

* **FindBugs**: found no problems.

* **CheckStyle**: it found 12 problems, which are the following ones:

![p1](https://github.com/MartaMolinaGutierrez/ISO2-2021--Testing-P3/blob/8485a1875c6fe6396837ca3cf5ab21d59e956915/Documentation/Imagen1.png)

In fact, the own plugin (CheckStyle) gives us more information on the specific problems and their location:

![p2](https://github.com/MartaMolinaGutierrez/ISO2-2021--Testing-P3/blob/8485a1875c6fe6396837ca3cf5ab21d59e956915/Documentation/Imagen2.png)

As we can see, in the project we only found syntax errors, which in fact is good news, because those errors should imply little risk and little effort to be corrected, as it will be explained in later sections of this maintenance plan.

## 3. Exploratory analysis of changes

Once we know the problems that we have in the project, it is time to explain different alternatives for solving these changes. Since we only have syntax errors in the project, the way we decided they could be solved is:

* **Re-implement the whole project following unified syntax rules**: this alternative would consist in “throwing the system away” and building a new one making sure that all developers use the same set of syntax rules (predefined according to the “good programming practices”), so that the final result is a correct system in terms of both functionality and syntax.

* **Modify the current project to meet the correct syntax rules**: this alternative would consist in simply modifying the lines of code that give errors or introducing files (like package info file) to avoid the syntax errors that were shown in the previous analysis, to get a system that works as it is expected (it proved to work fine after testing), but that is also correct from the syntactical point of view.

We decided that the most suitable way to solve the errors is the second one, because the errors are syntax errors.

## 4. Priority Criteria for changes

We established the priority of the changes. For us, the priority of the changes will be determined by the risk, that is, the criticalness of the changes. For that reason, we will consider the following criteria (it goes from 1 to 4, where 1 means highest priority and 4 means lowest priority):

**1. Failures**: they are the most critical error, and as a result, they are given the highest possible priority. It refers to the system on production not working as it is expected under certain circumstances. They can be detected with “FindBugs” plugin, but in the specific case of this maintenance plan there are none of them.

**2. Dead code**: they are next in this criticality scale that we propose. It simply refers to unused variables, methods… or in general any unused piece of code that can lead to problems in the future. They can be detected with “PMD” plugin, however, in the case of this project, we have no dead code.

**3. Repeated code**: this would be the next step in the criticality scale. It is related to duplicated code in the project, and it can easily be checked with “CPD” plugin. In this project we do not have duplicated code.

**4. Syntax errors**: it is the type of change to be considered last in this criticality scale. It is related to errors in the syntax. They can be checked with the “CheckStyle” plugin, and in this case, we have 12 of them.

When correcting the errors, it is important to remark that changes in the same category (for instance syntax changes) should also be prioritized. In our case, we decided that if 2 changes belong to the same category, we will perform one over another based on the required effort. If they require more effort, they will be solved earlier than those requiring less effort (to avoid a fake illusion of a great advance that is not happening). For instance, in the syntax errors we can consider that the naming of the package has more priority than solving an error related to a trailing whitespace.

## 5. Feasibility analysis of changes

We have detected three type of sytax errors changes, based on the required effort they would take. 

* On the one hand we have the **package name error**. It is the hardest change to be performed, bacause it may cause problems with the “pom.xml” files. So this will be the first one to be solved. 

* On the other hand, we have **changes that must be made in the code** (remove white spaces and block changes). These changes will be performed secondly.

* Finally, we have **docummentation changes**, for preventive maintenance.

## 6. Assignments of tasks to developers

We have divided the tasks the following way:

* Change package name: team Raul and Marina

* Code changes: team Marta and Ismael

* Add a package-info java file and add a Javadoc comment: team Elena and Luis Javier

## 7. Plannification

The start date would be the 1st of February, and the planning is to make all the changes between the 1st and the 2nd of February, but following the established order, so via WhatsApp we will be communicating once each change is made.