# What is Metropolis?
Metropolis is a code visualization aid to help in review and analysis. It creates 3D representations of modules of code and builds a cityscape to help reviewers pin point areas of interest. It provides a 3D treemap which uses static code metrics, source control data, and other user data to pin point hotspots in the codebase that warrant more investigation (e.g. cyclomatic complexity, lines of code, number of touches in source control, etc).

### Example - Hibernate
<p align="center"><img alt="Cityscape of Hibernate" src="https://raw.githubusercontent.com/dahood/metropolis/master/example-metropolis.png"/></p>

Hibernate has over 330,000 lines of code and an average toxicity of 1.335. You can see some areas are very good, but given the size and complexity of this project there are areas of concern highlighted in red. Using Metropolis's code inspector you can view these classes to review this code.

### What are Code Visualization and How can I use them?

Read through the [[Codebase Analysis Primer|Code-Analysis-Primer]] to understand more about code quality measures and how they can be used on software development teams to improve maintainability of the code.

## Current Version
Metropolis is in beta. You can see the latest here on github or pull the most stable branch off npm.

NPM package: [https://www.npmjs.com/package/metropolis-core](https://www.npmjs.com/package/metropolis-core)

If you find an issue please report [issues here](https://github.com/dahood/metropolis/issues).

## User Guide
If you are interested in how to use metropolis we encourage you to look through the [[User Guide|User-Guide]]

## Developer Guide
For Developers wanting to extend or contribute to Metropolis please read the [[Developer's Guide|Developers-Guide]]. Most of the focus right now is on developing extensive parsers to help collect metrics, but there is work actively going on in visualization as well.

## License

See readme.md and LICENSE file included in the source code.

## Thank You
Last, but not least thank you to all the users and contributors. Metropolis wouldn't be possible without the support of a number of contributors. Thank you [JetBrains](https://www.jetbrains.com/) for supporting us with licenses for ReSharper, IntelliJ IDEA, and TeamCity agents!

![JetBrains Software Logo](http://resources.jetbrains.com/assets/media/open-graph/jetbrains_250x250.png)
