# eeProv Self-Guided Tutorial

After completing this tutorial, you should be able to use R Data Derivation Graphs (DDGs) and the eeProv visualizer to help you understand and debug R scripts.

This tutorial is based upon the data and analysis from [this commentary](http://www.ncbi.nlm.nih.gov/pmc/articles/PMC4460298/). The replication tools were obtained from Larsen, Erik Gahner, 2016, "Replication Data for: Commentary on: People search for meaning when they approach a new decade in chronological age. Frontiers in Psychology 6:792.", doi:10.7910/DVN/PLEZWE, Harvard Dataverse, V1 [UNF:6:eA57mOniFswMzgUXUCqgCA==]

**We have modified parts of this data distribution for pedagogical purposes. In particular, any storytelling around sloppy data curation and management is purely fictitious -- this data set exhibits best practices in data citation and reproducability.**  In fact, we picked it, because it was easy to access the data and reproduce the figures!

## Background

You've been recruited to join the research team on this project. Unfortunately the graduate students who did all the work have long since departed and all you're left with is the published record. Fortunately, part of that published record includes the dataset and analysis tools, but shockingly, they are under-documented. We'll use eeProv as a combination debugger and scavenger hunt tool to help you get started understanding the data.

## Getting Started

Let's get started by downloading/finding all the code and data used in the paper. **Decide if this is on VM or to be downloaded.**

The R code is all contained in the file nineender-r.R, and there are a set of nine csv files that accompany it.

Open RStudio and let's run the script, as is, using `source("nineender-r.R")`.  You will see that the package loads several libraries and then outputs a message and a warning. Let's see what we can learn about this from the data derivation graph, rather than wading through the code.

Load the eeProv tools and then run the script again, this time under the watchful eye of eeProv, displaying the graph afterwards:

`library(RDataTracker)`

`ddg.run("nineender-r.R",display=TRUE)`

It will take a bit longer to run this time, but be patient! Then, use the graph to learn a few things about this analysis. See if you can answer the following questions using only the graph:

1. What does the analysis actually do? That is, does it produce any output?

2. From where is the warning message being generated?

_Hint #1_: Use the small image to the right to scroll over the graph looking for error (red) or file (orange) nodes.

_Hint #2_: Use the search bar at the top of the screen; select Error to find the warning message; select File to look for input and output files. You can then click on any of the entries in the search results and go directly to that node in the graph.

OK, now that we know what this script is producing, let's look at the output (open it locally on your machine) and compare it to the output in the [original commentary](http://www.ncbi.nlm.nih.gov/pmc/articles/PMC4460298/). Were you able to reproduce the published figure?

## Digging in a bit deeper

Let's see if we can figure out that warning message. It's kind of buried inside a big graph at the moment; let's see if we can do better. We are going to want to issue queries about where that warning came from. Doing that requires that we save the graph to the database (`File->Save to Database`).

Once you've saved the graph away, now let's try querying for the derivation of that pesky warning message. (Query->Show Value Derivation). After you've selected the script (`nineender-r.R`) and the timestamp, you'll find a selection box that contains all the values you might wish to examine. Select the warning message.  You should now see a subgraph showing exactly how/where that message came from. You can still click on the warning box to see the warnings, but you can now also click on the data values from which it was derived.





[[Self Guided Tutorial Answers]]
