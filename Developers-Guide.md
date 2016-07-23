# Setup Build with Gulp

1. Install Gulp CLI `$ npm install -g gulp-cli`
1. Install Gulp `$ npm install gulp`
1. Run npm from source `$ npm install .`
1. Run Gulp `$ gulp`

## Important Locations
Log Files: `C:\Users\<windows_user_name>\AppData\Roaming\npm\node_modules\metropolis\dist\logs`

Metrics Files: `C:\Users\<windows_user_name>\AppData\Roaming\Metropolis\Metrics`

Build Artifacts (msbuild output): `C:\Users\<windows_user_name>\AppData\Roaming\Metropolis\Build`

Screenshots: `C:\Users\<windows_user_name>\Documents\Metropolis\screenshots`

Auto-save folder: `C:\Users\<windows_user_name>\Documents\Metropolis\autosave`

# Release & Publish Instructions

**Latest release is at https://www.npmjs.com/package/metropolis**

Deprecated npm package: https://www.npmjs.com/package/metropolis-core (do NOT USE!!!)

use `gulp dist` to test your package before you release it. If a major release is planned replace `patch` with `minor` or `major` when using `npm version`. Sometimes it's also good to test uninstall `npm uninstall . -g` to ensure a clean uninstall.

**Release Process**

1. `$ gulp dist -m "notes about release"` _if you don't include a -m "commit message" then it won't publish to npm_

# What's in Development (beta)?

* Code Duplicates (using CPD)
* Easier C# metric collection (using msbuild & metropolis ignore file & fxcop)

## What's On the Horizon for version 1.0?
* Code Coverage CollectionSteps & InstanceReaders
  1. dotCover in C#
  1. Java?
  1. ECMA Script?
* Code Violations CollectionSteps & InstanceReaders 
  1. Java = checkstyle w/ [Google](https://github.com/checkstyle/checkstyle/blob/master/src/main/resources/google_checks.xml),  
  1. ECMA Script - eslint w/ [AirBnB](https://github.com/airbnb/javascript/tree/master/packages/eslint-config-airbnb)
  1. C# - FxCop??? 
* GitLog information - what files are most checked in/modified/merged?
  1. `git log --pretty=format: --name-only | sort | uniq -c | sort -rg | head -10`
  1. `git effort`

# How to Extend Metropolis

### Adding a parser of a new metric tool 

Example - cpd - copy paste detector in apache pmp. You would do the following:

1. Extend **IInstanceReader** (e.g. `ICPDReader`) - main responsibility of a reader is to parse out the metrics from the metrics results

To automate the parsing (highly recommended  since this is a pain to force users to do):

1. Extend **ICollectionStep** - automation step (or steps if composite like with JavaScript) that runs external parsers and analyzers like PuppyCrawler's Java Checkstyles in `src\Metropolis.Api\Collection\Steps`
1. Any settings files (like `.eslintrc.json` or `metropolis_checkstyle_metrics.xml` should be included in the solution under `src\Metropolis.Api\Collection\Settings` and ensure it is copied as type "Content" and "Always Copy" in visual studio project file.
1.  Include any collection metrics specific settings in `src\Metropolis.Api\CollectionSettings`. Don't forget to set the visual studio setting in the project on the file to type Content so it will come along with metropolis when it is installed for users. Look at `.eslintrc.json` and `metropolis_checkstyle_metrics.xml` as examples of this.
1. You can consider instead using the base class **BaseCollectionStep** and overriding it. If you have a multi step process (e.g. Eslint and Sloc results for ECMA Script) then use **CompositeCollectionStep**
1. If you use **BaseCollectionStep** create a constructor that sets useNodePath to true if you are leveraging a nodejs package, otherwise set it to false choose your own adventure (e.g. java checksytle, cpd, etc).
1. include nodejs dependency in `package.json` or...
1. If no nodejs package exists either create include the binary in `src\Metropolis.Api\Collection\Binaries` just like we did with checkstyle.jar

### Creating a CodeBase Analyzer

Example - your own toxicity score. You would do the following:

1. Extend **ICodebaseAnalyzer** (e.g. MyToxicityAnalyzer)
1. Add it to the **IWorkspaceProvider** and implement the logic (possibly need to reach into Metropolis.Api.Services)
1. Add it the menu on Canvas.cs



# Architecture Components

There are 5 components to be aware of in Metropolis:

1. Instance Readers - for data aquisition and parsing of information (enrich information with Analyzers)
1. Collection Steps - for automating collection activities that take in reader results (e.g. Checkstyle automation)
1. CodeBase Analyzers - for calculating static properties (e.g. Toxicity, Code Ownership Distribution)
1. Domain - representing the abstraction of a Codebase (e.g. Instance, CodeGraph, CodeContainer)
1. 3DModels & Layouts - for projecting a CodeBase into 3D space (e.g. SquaredLayout, CityLayout)

### Instance Readers

Implement IInstanceReader. Each parser impelments IInstanceReader so that it can parse and acquire information. This information can then be passed onto one or more Analyzers to enrich the data.

### Collection Steps

Implements ICollectionStep. Essentially this is automation for metric collection tools like checkstyle which rely on you to run through a build tools like Ant, Psake, or even npm. 

### Analyzers

Implements ICodebaseAnalyzer. Perform more complex parsing logic or calculations (e.g. calculating toxicity involves taking the natural log of all the properties).

### Domain

Abstract aspects of source code from a static analysis, source control, codebase test results (e.g. code coverage), and reusable software patterns (e.g. Repository pattern)

### 3DModels & Layouts

This is where all the Model3D libraries are used. All Matrix Transformations and Layouts (e.g. SquaredLayout, MagnitoLayout).