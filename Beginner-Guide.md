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
