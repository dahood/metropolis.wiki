## What is Code Analysis?

Code analysis is the review and interpretation of source code that helps determine the quality of the code. Historically peer based code reviews & code audits were the main method of performing code analysis. Since around 2009, the industry has been moving to use automated tools, for example [SonarCube](http://www.sonarqube.org/), to quickly review thousands of lines of code and focus on areas of interest.

Code analysis is a three step process: acquisition, analysis, and visualization. 

1. Collect all the information you can on the code using automated tools that scan thousands of lines of code. 
1. Analyze this information together into industry standard measures, like [cyclomatic complexity](https://en.wikipedia.org/wiki/Cyclomatic_complexity).
1. Visualize the code to help describe the overall and specific problems or challenges that the software team can focus on. 

Visualization tools like **Metropolis** speed up this labor-intensive process and allow the reviewer to spend more time on interpretation and in-depth analysis.

Code analysis assist in telling you how maintainable a piece of software is. If you were to read each line of code yourself, eventually you would say the code is good (e.g. easy to extend) or bad (e.g. hard to understand, full of complexity, etc). Instead of reading code line by line we have come up with metrics, like cyclomatic complexity, to helps us get to that determination across thousands of lines of code. Now we can in seconds using specialized programs like [Java Checkstyle](http://checkstyle.sourceforge.net/) scan codebases like Hibernate which has some 338,052 lines of code.

This page is only a primer on code analysis. For a more in depth treatment on code analysis take a look at the [[Further Reading]] section.

## Common Measures & Acronyms Used

**Lines of Code (LOC)** - the number of lines of source code within the application - rough indicator of size of the codebase

**Types or Files** - a unit or container of source code - think of it like an object in OO languages, or a file containing code (e.g. ECMA or Javascript)

**Code Density** - the Lines of Code divided by Types/Files

**Average Toxicity** - the average of all the types/files calculated toxicity score

**Absolute Toxicity** - raw toxicity score of all types/files

**Code Coverage** - the % of the code covered by an automated unit or functional test

**Code Duplicates** - the % of duplicate code that exists in the code base

**Code Violations** - the number of violations divided by the lines of code

## What is Code Density?

When trying to measure the size of a code base lines of code (LOC) is generally the most common way of describing this. However comparing a 300,000 line application to one that has 30,000 isn't very useful since it appears like the 30,000 line application is only 10% the size. 

A more useful way to measure size of the code base is to divide it by the number of classes (or files in JavaScript). This way a 300,000 line application that has 10,000 types comes out to 30.0 and the 30,000 line of code application that has only 100 types comes to 300.0. This helps understand the relative size of the code and gives an indication of the maintainability. 

A lower the code density the better, as it means you are able to evenly distribute the complexity of your software design.

## What is Average Toxicity?

If your code is hard to extend you might have some toxic, code. We use measures to indicate toxicity based on how much bad code there is in the system from what can be told from static code tools (e.g. cylcomatic complexity, number of methods in a type or file).

If using a scale of 0 to 10 like the [Richter scale for earthquakes](https://en.wikipedia.org/wiki/Richter_magnitude_scale) we get progressively worse and worse conditions in the code. An example of a toxicity of 10 might have methods with 15 parameters, be 1000 lines long and has complex Boolean logic nested within it. A toxicity of 0 would mean essentially clean and easy to extend code. For more information on code health please read Erik Doernenburg's helpful article on [How Toxic is Your Code?](http://erik.doernenburg.com/2008/11/how-toxic-is-your-code/).

## What is Absolute Toxicity?

This measure records the number of violations toxicity represents across the entire codebase. While the absolute score is hard to compare against different codebases, it helps to give a size of the technical debt that needs to be fixed.

In cases where the score is low relative to another it's easier to see how good or bad two different codebases are. For example if you had a raw score of 1000 and another codebase has a score of 4000 then it's easy to see that fixing the codebase with 4000 absolute toxicity is going to be 4 times more effort than the codebase with 1000.

Using absolute toxicity can give one a measure of relative toxicity.

## What are Code Duplicates?

Copy pasted code is not good. Refactor this to use libraries of common functionality. % duplicates should be low, like around 2 or 3% is acceptable. Anything higher confuses developers and affects their ability to fix bugs or enhance code.


## What is Code Coverage?

The approximate unit or functional test that exercises paths within the code. If you have 100 lines of code and 200 lines of test code the analyzer might report that you have 80% code coverage. While tools vary in how they measure this, the main point is here that there are tests that cover large parts of the functionality the application is responsible for.

80% is a good target to aim for, but 100% can give a lot of confidence. Just remember that code coverage is not a silver bullet, you can have code that is covered and have many bugs/errors in it. Read this [article](http://www.ncover.com/blog/code-coverage-myth-vs-reality/) for more on that.

## What are Code Violations?

These are generated by various tools and utilities that try to follow rules like "Don't name two things the same thing it's confusing!!". We simply count these critical or industry standard ones (e.g. Like don't have too many public properties on a class as it breaks encapsulation) and measure these over the total lines of code.

## Static Code Analysis - What to Look For?

Look for trends over time. The absolute values are less important than the deltas between iterations/sprints or whatever cycles you use. Similar to Agile software development has had the word Velocity abused time and time again as an absolute measure of productivity, people will tend to mis-use metrics like toxicity, code coverage, and duplicates out of context and without a historical trend to see things getting worse and worse.

There is plenty of less than perfect code, like Hibernate for example, that has had hugely successful usage in production code around the world. The point of toxicity is not to cast judgement, but to help coders see where the problems may be and get development time spent on cleaning up code to make it more maintainable and extendable.