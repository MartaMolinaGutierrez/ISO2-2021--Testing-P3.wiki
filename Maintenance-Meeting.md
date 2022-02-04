# MAINTENANCE MEETING 

Morning meeting for adding the neccesary code to the project, define the maintenance plan, execute it, generate the reports and extract some conclusions.

**BUSINESS OF THE DAY**

    1. Add plugins and analysers. Maintenance Plan Definition Report

    2. Initial situation

    3. Exploratory analysis of changes

    4. Priority Criteria for changes

    5. Feasibility analysis of changes

    6. Assignments of tasks to developers

    7. Changes report

    8. Conclusions

***

## 1. Add plugins and analysers. Maintenance Plan Definition Report

To perform the maintenance plan, we decided to include some quality plugins and analysers so as to be able to see the different errors that we had in the initial project. The extra plugins we introduced for the maintenance are:

* **PMD**: it will allow us to perform the verification of coding rules, to see whether they are met or not.

* **CPD**: it will allow us to check whether we have some duplicated code or not.

* **FindBugs**: it will allow us to scan for potential bugs in the project, so as to eliminate them.

* **CheckStyle**: it will allow us to see if coding style conventions (syntax, javadocs…) are met in the project or not.

The objective is to improve the project based on the analysis that we will perform on the results provided by the plugins after running maven site:site. For that reason, we will need to create a “Diagnostic Report” (to understand the initial situation and possible solutions).

The first thing we need to do is to create a diagnostic report. The main goal here is to understand what can be improved and how it could be improved. In order to do so, we need to understand the errors that we have in the already developed project.

We also detected that we needed to add a Main class so we can generate the diagnostic reports. This main class simply has to call the pther classes we want to analyse with that plugins.

## 2. Initial situation

After running the analysis of the plugins that we introduced in the pom, we obtained the following results:

* **PMD**: found no problems.

* *CPD**: found no problems.

* **FindBugs**: found no problems.

* **CheckStyle**: it found 269 problems.

As we can see, in the project we only found syntax errors, which in fact is good news, because those errors should imply little risk and little effort to be corrected, as it will be explained in later sections of this maintenance plan. The errors report can be seen in the following picture:

![p3](https://github.com/MartaMolinaGutierrez/ISO2-2021--Testing-P3/blob/54dc153f68d866020d066044a1aedfdc4067f7b8/Documentation/Imagen3.png)

## 3. Exploratory analysis of changes

Once we know the problems that we have in the project, it is time to explain different alternatives for solving these changes. Since we only have syntax errors in the project, the way we decided they could be solved is:

* **Re-implement the whole project following unified syntax rules**: this alternative would consist in “throwing the system away” and building a new one making sure that all developers use the same set of syntax rules (predefined according to the “good programming practices”), so that the final result is a correct system in terms of both functionality and syntax.

* **Modify the current project to meet the correct syntax rules**: this alternative would consist in simply modifying the lines of code that give errors or introducing files (like package info file) to avoid the syntax errors that were shown in the previous analysis, to get a system that works as it is expected (it proved to work fine after testing), but that is also correct from the syntactical point of view.

We decided that the most suitable way to solve the errors is the second one, but we have to study all kind of errors and evaluate.

## 4. Priority Criteria for changes

We established the priority of the changes. For us, the priority of the changes will be determined by the risk, that is, the criticalness of the changes. For that reason, we will consider the following criteria (it goes from 1 to 4, where 1 means highest priority and 4 means lowest priority):

**1. Failures**: they are the most critical error, and as a result, they are given the highest possible priority. It refers to the system on production not working as it is expected under certain circumstances. They can be detected with “FindBugs” plugin, but in the specific case of this maintenance plan there are none of them.

**2. Dead code**: they are next in this criticality scale that we propose. It simply refers to unused variables, methods… or in general any unused piece of code that can lead to problems in the future. They can be detected with “PMD” plugin, however, in the case of this project, we have no dead code.

**3. Repeated code**: this would be the next step in the criticality scale. It is related to duplicated code in the project, and it can easily be checked with “CPD” plugin. In this project we do not have duplicated code.

**4. Syntax errors**: it is the type of change to be considered last in this criticality scale. It is related to errors in the syntax. They can be checked with the “CheckStyle” plugin, and in this case, we have 269 of them.

When correcting the errors, it is important to remark that changes in the same category (for instance syntax changes) should also be prioritized. In our case, we decided that if 2 changes belong to the same category, we will perform one over another based on the required effort. If they require more effort, they will be solved earlier than those requiring less effort (to avoid a fake illusion of a great advance that is not happening). For instance, in the syntax errors we can consider that the naming of the package has more priority than solving an error related to a trailing whitespace.

## 5. Analysis of changes

We have detected three type of sytax errors changes, based on the required effort they would take. 

* On the one hand we have the **renaming error**. It is the hardest change to be performed, bacause it may cause problems between dependencies. So this will be the first one to be solved. 

* On the other hand, we have **changes that must be made in the code** (remove white spaces, line lengths...). These minor changes will be performed secondly.

* Finally, we have **docummentation changes** (missing javadoc errors), for preventive maintenance.

## 6. Assignments of tasks to developers

As we have to perform tasks sequentially and we are all in the same space, we are going to be working together, deciding weather the changes are beneficial or not.

## 7. Changes report

In order to make the changes we decided that firstly we have to determine if the change of that error is feasible for us or not. In all the cases, if the change implies a big re-implementation of the code, the change is not consider.

**7.1. Rename Method**

The name with a wrong format was from the class OutOfRangeException, and was the method OutOfRangeException. We checked the use of that method, and as it is the method from the exception and we do not really use it to handle the exception, we can change the name to outOfRangeException without any complication.

We solved all the naming errors that checkstyle adviced us, and we passed from 269 to 267 errors.

**7.2. Changes that must be made in the code**

Firstly we solved all the WhiteSpaceAfter and WhiteSpaceAround errors. We acepted to solve these errors because the code was not very extensive and can avoid problems with some compilators. After solving them we passed from 267 to 166 errors. 

We decided to not solve the FileTabCharacter error because it will cost many effort, and the risk it can cost is minimum.

Secondly we decided to modify the LineLength errors. We all agreed they were not hard to solve and they are good for a better view of the code. After solving them we passed from 166 to 155 errors.

Thirdly we tried to change the coding errors. We decided that it was not benefit for us solving the MagicNumber error because we would have to reimplement somo code and the risk it can cost is minimun and was tested. Also we decided to not solve the HiddenField error for the same reason. We managed to solve the MultipleVariableDeclaration because it was a low cost change. We passed from 155 to 161 errors (increment because of javaDoc errors).

In a fourth place, we checked if we could solve the HideUtilityClassConstructor, but it was a problem from the main class with no value and which will cost reimplementation cost of that class, so we decided to not solve it. We also figured out how to solve the VisibilityModifyier method, but as well as in other ocasions, the effort cost would be so high and would not be feasible.

Next, we saw which were the errors for rageXp and they were just trailing white spaces at the end of somo lines, so we solved them and passed to 150 errors.

Finally we looked for the misc errors, we evaluated them and we decided that they were not feasible for us because they will cost so many effort and cost.

**7.3. Documentation Changes**

These changes are so good for preventive maintenance. Although we made them lastly because they were not risky, they possibly are the most important ones. 

Firstly we added the package-info.java file, indicating the authorship, info about the classes in the package and version. Lastly we added comments for each variable defining a class and for each method in a class.

**8. Conclusions**

After this proccess, the results are:

![p4](https://github.com/MartaMolinaGutierrez/ISO2-2021--Testing-P3/blob/54dc153f68d866020d066044a1aedfdc4067f7b8/Documentation/Imagen4.png)

We have seen that maintenance is not an automatically carried out task. There are many decisions that must be taken in a project already working, and as a team, we had to take those decisions, balancing the effort and cost those changes would carried out. Maintenance also brings a lot of improvement in a software project, and in this project can be seen. The better improvement suggested by the plugins in this project, are the documentation suggestions. They bring a lot of information for future versions of the software. 