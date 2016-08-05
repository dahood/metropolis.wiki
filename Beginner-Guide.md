# Welcome to Metropolis

To get started you can follow the **Tip's of the Day** for help on how to use Metropolis to improve your code quality and use the tool itself (you can also disable these tips it at start-up if they get annoying).

If you are new to code analysis it might be helpful to read through the [[Code Analysis Primer]] to get familiar with terms used like toxicity, code duplicates, etc before proceeding with running an analysis of your code.

## How To Import Your Code?

![Metropolis Ribbon Menu](images/main-menu.png)
Follow these steps to import your code into metropolis:

1. Click on the "Import Data and Code Metrics"
1. Fill out the form (including the name of the project, source code type, and source code location)
1. Click "Run Analysis"
1. Use camera controls to get the perfect screenshot
1. Use the code inspector to view individual code files

**Re-running your code**

You can refresh or rerun your visualization based on the same settings you used last time (so long as your source code is in the same place). Just click **Re-run Project Metrics** and wait for your analysis to be completed.

By default Metropolis will auto-save your last run and save it in your user's save folder so you can compare it to previous points in time.

## Important Locations
Screenshots: `C:\Users\<windows_user_name>\Documents\Metropolis\screenshots`

Auto-save folder: `C:\Users\<windows_user_name>\Documents\Metropolis\autosave`

Log Files: `C:\Users\<windows_user_name>\AppData\Roaming\npm\node_modules\metropolis\dist\logs`

Metrics Files: `C:\Users\<windows_user_name>\AppData\Roaming\Metropolis\Metrics`

Build Artifacts (msbuild output): `C:\Users\<windows_user_name>\AppData\Roaming\Metropolis\Build`

## Camera Controls

* To pan up and down HOLD DOWN - CTRL
* To pan side to side HOLD DOWN - SHIFT
* To free form rotate the view HOLD DOWN - ALT
* To rotate on Y-axis HOLD DOWN - SHIFT ALT
* To rotate on X-axis HOLD DOWN - CTRT ALT
* To zoom use the mouse wheel or gesture on your touch screen

## Why Bother with Code Metrics & Visualizations?

People often wonder what good (and bad) software looks like so we have started to post some [[examples]] of  open-source software projects. All code has areas that require improvement and even the best software cannot avoid this truth. We measure code quality with metrics and visualizations to help us get a sense of where we are relative to where we have been. It's easy to focus on an absolute score, but it's important to focus on the delta between iterations of development. We want to see things trend towards better and better scores until we reach a good level. Striving for perfection in code metrics is missing the point, these visuals are street lights to help keep us on the road towards effective and reliable software.


### Scoring your Application's Code Health

| Metric            | ECMA Script / JavaScript  | Java              | C#               |
|-------------------|---------------------------|-------------------|------------------|
| [Average Toxicity](https://github.com/dahood/metropolis/tree/master/src/Metropolis.Api/Analyzers/Toxicity)  |  less than 0.65           | less than 0.8             | less than 0.6     |
| Absolute Toxicity |  less than 1,000          | less than 1,000   | less than 1,000  |
| Code Density      |  less than 80 		| less than 60      | less than 15     |
| Code Duplicates   |  less than 5%             | less than 5%      | less than 5%     |
| Code Coverage     |  greater than 70%         | greater than 70%  | greater than 70% |

The above table was created after performing multiple code reviews both with and without Metropolis. If you are meeting or exceeding all of these metrics then you probably have an acceptable level of technical debt within the system. However, if your scores are going in the opposite direction of these numbers then your technical debt is likely causing significant problems with maintainability (e.g. adding new features, fixing bugs quickly, etc).

### What's a Great Score?

While hitting the targets from the above table are acceptable, the real goal is to get a great score. Scores in the ranges on the table below are exemplars of well crafted software.

| Metric            | ECMA Script / JavaScript  | Java              | C#               |
|-------------------|---------------------------|-------------------|------------------|
| Average Toxicity  |  less than 0.4            | less than 0.6     | less than 0.3    |
| Absolute Toxicity |  less than 400            | less than 400     | less than 400    |
| Code Density      |  less than 70      	| less than 45      | less than 12     |
| Code Duplicates   |  less than 3%             | less than 3%      | less than 3%     |
| Code Coverage     |  greater than 80%         | greater than 80%  | greater than 80% |

## Layouts and Heat Maps

Metropolis has different code layouts and heat maps to visualize different points of view. Metropolis has a squared and city layout which give a different look to the code base you are reviewing. It also has a toxicity and a duplicate heat map. More heatmaps are in development (e.g. Code Coverage, Violations, source control access history, etc).

You can combine the layouts and heatmaps in any combination such as Squared & Toxicity:

![Metropolis Code Inspector](images/layout-toxicity.png)

Or City layout with Duplicates:

![Metropolis Code Inspector](images/layout-duplicates.png)


## Code Inspector
Right click the building to display the details of the code.

![Metropolis Code Inspector](images/code-inspector1.png)

