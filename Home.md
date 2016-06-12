# What is Metropolis?
Metropolis is a code visualization & analysis tool to help gather metrics as well as review them. It projects a 3d- treemap, commonly called a **code city**.This helps group code into logical units that can be easier to visually spot where the problems are.

Metrobot (aka the wizard) will allow you to input a little bit of information about your codebase (e.g. ECMA 6, src directory, and eslint ignore file) and it will collect all the metrics into the visualizer for you.
Metrobot continues to learn to read more metrics files and is able to understand more dimensions of code quality (e.g. code duplicates, defects, code violations, code coverage, toxicity, etc). 

The term code city originated with [Richard Wettel](http://wettel.github.io/) smalltalk based visualizer named CodeCity, this project would not have existed without his vision.

## How to Install

### Windows Instructions
1. Install NodeJS on [Windows](https://nodejs.org/dist/v6.1.0/node-v6.1.0-x64.msi)
1. `npm install -g metropolis` 

Currently, Metropolis only support Windows sorry no [WPF on Mono yet](http://www.mono-project.com/docs/gui/wpf/). 

### Mac Instructions
1. Run Windows by installing [Parallels] (http://www.parallels.com/ca/products/desktop/buy/?pd&new)
1. Buy a copy an [Windows](http://www.microsoftstore.com/store/msca/en_CA/pdp/productID.320386900)
1. Follow Windows instructions


## How Do I Get Started?
After installing please read the [[Beginner-Guide]] or follow the Tip's of the Day tool in order to import your code and visualize it.

## Example - Hibernate
<p align="center"><img alt="Cityscape of Hibernate" src="https://raw.githubusercontent.com/dahood/metropolis/master/example-metropolis.png"/></p>

Hibernate is an object relational mapping tool used to speed up development of applications. Hibernate has over 338,052 lines of code and an average toxicity of 1.3681. You can see some areas are very good, but given the size and complexity of this project there are areas of concern highlighted in red. Using Metropolis's code inspector you can view these classes to review this code.

## Current Version
Metropolis is in beta. You can see the latest here on github or pull the most stable branch off npm.

NPM package: [https://www.npmjs.com/package/metropolis](https://www.npmjs.com/package/metropolis)

If you find an issue please report [issues here](https://github.com/dahood/metropolis/issues).

## Developer Guide
For Developers wanting to extend or contribute to Metropolis please read the [[Developer's Guide|Developers-Guide]]. Most of the focus right now is on developing extensive readers to help collect metrics, but there is work actively going on in visualization as well.

## License

See readme.md and LICENSE file included in the source code.

## Thank You
Last, but not least thank you to all the users and contributors. Metropolis wouldn't be possible without the support of a number of contributors. Thank you [JetBrains](https://www.jetbrains.com/) for supporting us with licenses for ReSharper, IntelliJ IDEA, and TeamCity agents!

![JetBrains Software Logo](http://resources.jetbrains.com/assets/media/open-graph/jetbrains_250x250.png)
