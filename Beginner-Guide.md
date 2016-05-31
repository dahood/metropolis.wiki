# Welcome to Metropolis

Thank you for trying out metropolis, we are actively developing it to improve the experience. Please feel free to post any feedback to our github issues page.

To get started watch this video: YouTube.com/awesome-greg

## Camera Controls

* To pan up and down HOLD DOWN - CTRL
* To pan side to side HOLD DOWN - SHIFT
* To rotate the view HOLD DOWN - ALT
* To zoom use the mouse wheel or gesture on your touch screen

## Code Inspector

* Right click the building to display the details of the instance (e.g. class or file depending on the language)

## Introduction

Visualizations are a three step process:

1. Collect Data
2. Analyze Data (e.g. toxicity calculation)
3. Visualize it (e.g. city layout, squared layout, code quality radar, ...)


## Collection Data

This tends to be the hardest and least valuable part of the producing codebase visualizations. We have to use a variety of open source tools and write parsers to import the data into Metropolis. Once that is complete we can then run analyzers (e.g. Java Toxicity Score) to enrich the dataset.

You can use the the Gather Analysis Wizard (aka metro-bot) to simplify the process considerably. 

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