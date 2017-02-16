# eeProv Self-Guided Tutorial

After completing this tutorial, you should be able to generate and use R Data Derivation Graphs (DDGs) and the eeProv visualizer to help you understand and debug R scripts. We will then be asking for your honest feedback on the functionality and usability of eeProv.  So, we ask you to take notes as you work on reactions and suggestions so that you may include them in the survey we ask you to complete at the end.  Thank you for your help!

This tutorial is based upon the data and analysis from [this commentary](http://www.ncbi.nlm.nih.gov/pmc/articles/PMC4460298/). The replication tools were obtained from Larsen, Erik Gahner, 2016, "Replication Data for: Commentary on: People search for meaning when they approach a new decade in chronological age. Frontiers in Psychology 6:792.", doi:10.7910/DVN/PLEZWE, Harvard Dataverse, V1 [UNF:6:eA57mOniFswMzgUXUCqgCA==]

**We have modified parts of this data distribution for pedagogical purposes. In particular, any storytelling around sloppy data curation and management is purely fictitious -- this data set exhibits best practices in data citation and reproducability.**  In fact, we picked it, because it was easy to access the data and reproduce the figures!

## Background

You've been recruited to join the research team on this project. Unfortunately the graduate students who did all the work have long since departed and all you're left with is the published record. Fortunately, part of that published record includes the dataset and analysis tools, but shockingly, they are under-documented. We'll use eeProv as a combination debugger and scavenger hunt tool to help you get started understanding the data.

## Getting Started

You will find the R code and data files for this tutorial in the tutorial folder on the Desktop of the virtual machine.

The R code is all contained in the file nineender-r.R, and there are a set of nine csv files that accompany it.

**NOTE: this tutorial was a part of a workshop. If you don't have the virtual machine and would still like to conduct the tutorial on your own, you can obtain the ninender-r.R script [here](https://raw.githubusercontent.com/End-to-end-provenance/fp-meaning/master/R/nineender-r.R).**

Open RStudio and create a new project in the eeProvTutorial folder (File->New Project->Existing Directory). Now, run the script in the console window, using `source("nineender-r.R")`.  You will see that the package loads several libraries and then outputs a message and a warning. Let's see what we can learn about this from the data derivation graph, rather than by digging into the code.

Load the eeProv tools and then run the script again, this time under the watchful eye of eeProv, displaying the graph afterwards:

    library(RDataTracker)
    ddg.run("nineender-r.R",display=TRUE)

It will take a bit longer to run this time (up to a couple of minutes), but be patient! Then, use the slider on the right to explore the graph. See if you can answer the following questions using only the graph:

    1. What does the analysis actually do? That is, does it produce any output?

    2. What are the various parts that comprise the output?

    3. From where is the warning message being generated?

_Hint #1_: Use the small image to the right to scroll over the graph looking for error (red) or file (orange) nodes.

_Hint #2_: Use the search bar at the top of the screen; select Error to find the warning message; select File to look for input and output files. You can then click on any of the entries in the search results and go directly to that node in the graph.

## Examining subgraphs

Let's see if we can get a simpler view of that warning message; it's kind of buried inside a big graph at the moment. We are going to want to issue queries about where that warning came from. Doing that requires that we save the graph to the database (`File->Save to Database`).

Once you've saved the graph away, let's try querying for the derivation of that pesky warning message. (Query->Show Value Derivation). After you've selected the script (`nineender-r.R`) and the timestamp, you'll find a selection box that contains all the values you might wish to examine. Select the warning message.  You should now see a subgraph showing exactly how/where that message came from. You can still click on the warning box to see the warnings and the data values from which it was derived.

    4. Does it look like we're going to be able to address this warning?

## Making your graph collapsable and expandable

Viewing that subgraph may have made you long for a somewhat more concise representation of the graph -- wouldn't it be nice if we could create a view of the graph that fit on a single screen, zooming in on more detail when we need it? Let's see if we can make that happen. Notice that about three quarters of the way down the graph, there are a a couple of blue nodes (57-transform_data and 65-code_end_digit).  These are expandable nodes and actually represent a more detailed subgraph inside them. Click on the nodes and expand the graph; clicking on the green nodes that appear will collapse the graph back to its original representation.

eeProv automatically creates expandable nodes for functions that it can examine (i.e., that are written in R). But perhaps you want to add some structure to the graph absent functions. Let's see how to do that.

Exit the visualizer and go back to RStudio. Open up the `nineender-r.R` file. (File->Open)

You'll notice that the code is nicely broken up into individual processing stages. eeProv lets us add some annotations that will reflect those stages in the graphs we generate. The two functions you'll want to use are `ddg.start(label)` and `ddg.finish(label)`. Let's say that we want to group all the data input operations together. We could please a ddg.start at line 29 and ddg.finish at line 41. That might look something like this:

    ddg.start("Read Data")
    s1.w1 <- read.csv("wvs-w1.csv")
    s1.w2 <- read.csv("wvs-w2.csv")
    s1.w3 <- read.csv("wvs-w3.csv")
    s1.w4 <- read.csv("wvs-w4.csv")
    s1.w5 <- read.csv("wvs-w5.csv")
    s1.w6 <- read.csv("wvs-w6.csv")
    
    ## Load AH data and create age and nine-ender variables
    ### AH
    s1.ah <- read.csv("study-1-pnas-18886.csv")
    s1.ah$NineEnd <- ifelse(s1.ah$NineEnd == 9, 1, 0)
    ddg.finish("Read Data")

Add these calls to `ddg.start` and `ddg.finish`, and run your script again under the watchful gaze of eeProv (`ddg.run("nineender-r.R")`).

While that's running, go ahead and add other pairs of calls to break the script into logically distinct regions. It's important that the strings passed to `ddg.start` and `ddg.finish` are identical, as that's how eeProv matches them up. When we added such annotations, we ended up with nine such chunks, but you may like a different breakdown. Note that you can also nest start/finish pairs.

When your script finishes running, you can display the graph using `ddg.display.ddg()`.

You'll notice that you have some new blue nodes -- these are expandable nodes. Clicking on them shows you the detail within. Clicking on the green start/end nodes lets you collapse the expanded graph.

## Hey, did we generate the correct output?

OK, now that you're feeling more comfortable finding your way around data derivation graphs, let's look at the output in the file results.jpeg (open it locally on your machine). Compare the image to the Figure 1 in the [original commentary](http://www.ncbi.nlm.nih.gov/pmc/articles/PMC4460298/). Were you able to reproduce the published figure?

If your code works like ours, one of the figures is not correct.

    5. Which data item in the graph corresponds to the incorrect output?

OK, can you obtain the subgraph that shows where this item came from?

_Hint #3_ : It seems that you want to "Show Value Derivation."

_Hint #4_ : That was a Query we used before... (remember that you have to save your graphs to the database before you can query them).

    6. Which input file is responsible for the erroneous data?

Once you've identified the errant file, let's download it from the [dataverse repository](https://dataverse.harvard.edu/dataset.xhtml?persistentId=doi:10.7910/DVN/PLEZWE) again and see if perhaps the copy on your appliance got "corrupted."

You'll notice that the file is not available in .csv format. That's OK, let's download the .tab format.  We'll want to convert it to a csv, and we might also like to capture the provenance of that transformation, so let's try another feature of eeProv. We are going to be typing a few R commands into the console and we'd like to keep track of the data derivation. We can do this by bracketing the statements between `ddg.init()` and ddg.save(). Try the following sequence:

    ddg.init()

    tab = read.delim("study-5-pnas-19017.tab")

    write.table(tab,file="study-5-pnas-19017.csv", sep=",")

    ddg.save()

You'll see a message indicating that you've created another data derivation graph. Bring that up in the visualizer, using `ddg.display.ddg()`.

You should see that you've got a nice simple graph showing the transformation.  Let's save that to the database (File->Save to Database).  Now, rerun the analysis, producing a new data derivation graph (`ddg.run("nineender-r.R", display=TRUE)`). Note that you'll have to exit the visualizer to do this.

How does the `results.jpeg` file look?

Congratulations!  You are now an experienced eeProv user.

# Post Tutorial Survey
After you have completed the tutorial, please take a minute and complete [this survey](https://docs.google.com/forms/d/1xEBLi7m0A93EazI3A14JP5yMsEtiRpjq2G4Hezf78yY/viewform).

[[Self Guided Tutorial Answers]]
