# Advanced Guide

Collecting metrics without Metrobot is sometimes desired.

This is how you do it...


## Java

* Checkstyle Setup: First make sure to download and install checkstyle-all-jar.jar into your CLASSPATH
* Checkstyle command:

`java com.puppycrawl.tools.checkstyle.Main -c metropolis\CollectionTools\checkstyle\metropolis_checkstyle_metrics.xml -f xml -o metropolis_import.xml .\src\folder`



## ECMA Script & JavaScript

* Install ESlint: `npm install -g eslint`
* ESLint Command: 

`eslint -c metropolis\CollectionTools\eslint\.eslintrc.json -o .\output-eslint.xml -f checkstyle .\src\folder`

* Install SLOC: `npm install -g sloc`
* SLOC Command: `sloc -d -f csv src/folder -> output-sloc.csv`


## .NET (C#)

**Option 1) Run VS Metrics from Studio and save as Excel, then save the data as CSV**

Option 2) Run Metrics.exe after installing Visual Studio Metrics Powertools

1. Install [Metrics Powertool for Visual Studio 2015](https://www.microsoft.com/en-us/download/details.aspx?id=48213)
1. `$ cd C:\Program Files (x86)\Microsoft Visual Studio 14.0\Team Tools\Static Analysis Tools\FxCop`
1. `$ metrics.exe /f:somefile.dll,someotherfile.dll /o:metrics_metropolis_output.xml`