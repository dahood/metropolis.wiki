1. Collect Metrics
* ECMA Script / JavaScript

```
#!sh
sloc -d -f csv src/folder -> output-sloc.csv
```

* checkstyle

1. First make sure to download and install checkstyle-all-jar.jar into your CLASSPATH
2. Run Checkstyle command below:

```
#!sh

java com.puppycrawl.tools.checkstyle.Main -c metropolis_checkstyle_metrics.xml -f xml -o metropolis_import.xml src/folder
```
3. Import metropolis_import.xml into Metropolis

* Eclipse + metrics2 plugin (http://metrics2.sourceforge.net/) - ideally wrap metrics2 JAR into a command line utility or directly into metropolis

* IntelliJ?

* C# Metrics - Visual Studio Metrics

2. Navigate City, layouts... etc
3. Enrich dataset (need logs to find duplicates)