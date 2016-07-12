# eeProv Guided Tutorial

This guided tutorial will introduce you to the eeProv tools.  It assumes that you are using our virtual machine or that you have installed R, RStudio, and the eeProv package on your computer.

We’ll start with a very simple example.  Download the following script to your computer and open it in R Studio:  [eeProvCalculateSquare.R](http://harvardforest.fas.harvard.edu/sites/harvardforest.fas.harvard.edu/files/eeprov/eeProvCalculateSquare.R).  This script contains a single function that returns the square of a value.

To run the script and create a DDG (data derivation graph), set the R working directory to the directory where the script is located, use the library function to load the eeProv package (RDataTracker), and enter the following commands at the R console:
```
ddg.run(“eeProvCalculateSquare.R”)
ddg.display.ddg()
```

If you like, you can do the same thing with a single command:
```
ddg.run(“eeProvCalculateSquare.R”, display=TRUE)
```

Note that you’ll need to close the eeProv visualizer (DDG Explorer) before continuing to work in R.

In DDG Explorer, check the Preference menu to make sure that the legend is displayed and line numbers in node labels are showing.  Note that DDG / Show attributes displays information about the computing environment when the script was run.

In the DDG, procedural nodes (connected by blue arrows) show the individual steps that were performed as the script executed.  Note that portions of the DDG may be expandable (light blue nodes) or collapsible (green Start and Finish nodes).  Click on a procedural node to see its location in the original script or the elapsed execution time represented by that step.  Note: depending our your system, you may need to use control-click, command-click, or right-click.

In the DDG, data nodes (connected by red arrows) represent intermediate data values that may be created by one step and then used as input to one or more subsequent steps.  Click on a data node to see its value.

To step through execution of the script, use the following command:
```
ddg.run(“eeProvCalculateSquare.R”, debug=TRUE)
```
Each time you press Enter, the next command to be executed will be displayed in the R console.  To see the DDG for the last command executed, enter “d” or “D” followed by Enter.

For longer scripts you may wish to set breakpoints where you can stop execution and examine the DDG. This can be done by inserting “ddg.breakpoint()” at one or more places in the script.  Alternatively you can set breakpoints at the R command line.  For example, the following command:
```
ddg.set.breakpoint(“eeProvCalculateSquare.R”, 7)
ddg.set.breakpoint(“eeProvCalculateSquare.R”, 12)
ddg.run(“eeProvCalculateSquare.R”)
```
will pause execution of the script at lines 7 and 12.  Use ddg.list.breakpoints() to see a list of current breakpoints and ddg.clear.breakpoints() to remove all breakpoints.  Breakpoints can also be removed by clearing the R environment.

Now let’s try a more complicated example.  Download the following script to your computer and open it in RStudio:  [eeProvStreamDischarge.R](http://harvardforest.fas.harvard.edu/sites/harvardforest.fas.harvard.edu/files/eeprov/eeProvStreamDischarge.R).  This script is adapted from a script used at the Harvard Forest to process real-time data from a stream gage on Bigelow Brook.  It uses data from sensors in the field and start and end dates set in the script to create a time-series plot of stream discharge and save it as a jpeg file.  Note: this script uses the chron package (available from CRAN) and requires a network connection to download the data file.

Use the following commands to run the script and view the DDG:
```
ddg.run(“eeProvStreamDischarge.R”)
ddg.display.ddg()
```
Experiment with clicking on the data nodes to see how their values evolve as the script executes.  Also experiment with tracing the red arrows to see how data values are created and used.  Click on the final data node (stream_discharge.jpeg) to see the plot created by the script.  Note that the Search feature can be used to find nodes of a particular type.

Now let’s take a look at how the eeProv tools might be used to troubleshoot an R script.  In the script, change the value of “start.date” to “2017-01-01”, save this change, and rerun the script with ddg.run.  Note that R returns both an error message (“Error in xy.coords…”) and a warning (“no non-missing arguments to max…”).

Now use ddg.display.ddg to open the eeProv visualizer and use Search to locate error nodes.  Note that the R error message and warning were captured in error.msg and warning.msg nodes, respectively (click to see messages), and that their position in the DDG tells us where things went wrong.  By clicking on the data nodes we can see that the value of ymax (-Inf) is clearly not right.  Working our way back up the DDG, we find that the data frame used for the plot (qq) is empty, but the data frame that contains the original sensor data (bu) is not, so we focus on procedural node 15 where qq is created from bu.  Looking at the red arrows, we see that the inputs to this step are start.date, end.date, and bu.  Clicking on each of these in turn, we find that the problem is the value of start.date.

The eeProv tools are optimized to work with R scripts.  However it is also possible to capture console sessions in a DDG. To do this, enter “ddg.init()” to initiate creation of a DDG and “ddg.save()” to save the DDG.  Try the following example in the R console:
```
ddg.init()
x <- 7
y <- 9
z <- x^y
ddg.save()
ddg.display.ddg()
```
There are some limitations to this approach which are discussed in the eeProv documentation.

We welcome your comments and suggestions for this tutorial.

The eeProv Team
