# Java

* Checkstyle Setup: First make sure to download and install checkstyle-all-jar.jar into your CLASSPATH
* Checkstyle command:

`java com.puppycrawl.tools.checkstyle.Main -c metropolis\CollectionTools\checkstyle\metropolis_checkstyle_metrics.xml -f xml -o metropolis_import.xml .\src\folder`



# ECMA Script & JavaScript

* Install ESlint: `npm install -g eslint`
* ESLint Command: 

`eslint -c metropolis\CollectionTools\eslint\.eslintrc.json -o .\output-eslint.xml -f checkstyle .\src\folder`

* Install SLOC: `npm install -g sloc`
* SLOC Command: `sloc -d -f csv src/folder -> output-sloc.csv`


# .NET (C#)

Run VS Metrics from Studio (possibly run from command line)