# eeProv Self-Guided Tutorial

After completing this tutorial, you should be able to use R Data Derivation Graphs (DDGs) and the eeProv visualizer to help you understand and debug R scripts.

This tutorial is based upon the data and analysis from Lorenz, Jan; Rauhut, Heiko; Kittel, Bernhard, 2014, "Experimental
Data: Majoritarian Democracy undermines truth-finding in deliberative committees", http://dx.doi.org/10.7910/DVN/26907, Harvard Dataverse,V4 [UNF:6:V/0A8ejxB9Eo/OYxIHFm3Q==] from the corresponding publication "Majoritarian democracy undermines truth-finding in deliberative committees," Jan Lorenz, Heiko Rauhut, Bernhard Kittel Research & Politics May 2015, 2 (2) Majoritarian democracy undermines truth-finding in deliberative committees Jan Lorenz, Heiko Rauhut, Bernhard Kittel Research & Politics May 2015, 2 (2) doi: 10.1177/2053168015582287.

**We have modified parts of this data distribution for pedagogical purposes. In particular, any storytelling around sloppy data curation and management is purely fictitious -- this data set exhibits best practices in data citation and reproducability.**  In fact, we picked it, because it was easy to access the data and reproduce the figures!

## Background

You've been recruited to join the research team on this project. The [published paper](http://rap.sagepub.com/content/2/2/2053168015582287.full.pdf+html) has a large number of figures in it, and the team would like to prepare a new edition of the paper, including some minor changes to the figures. When you begin working, you discover that the software you have at your disposal doesn't seem to generate the same figures that appear in the paper! Let's see if we can use eeProv to help us figure out what the problem is.

## Getting Started

Let's get started by downloading/finding all the code and data used in the paper. **Decide if this is on VM or to be downloaded.**

The R code is broken into the following six files:

1. LorenzRahutKittel_DataFigures_v3.r -- creates all the figures for the paper.

2. setup.r -- initial data processing and creation of global variables used throughout the package.

3. groups.r -- (helper used by setup) aggregates the raw data into groups for graphing.

4. figures.r -- functions to generate each figure.

5. maketex.r -- (helper used by some of the figure generation functions)

6. runfig.r -- script that lets you generate one or more figures. Requires the global figlist to contain the list of figures that you want to create. Possible figures are: "figure1", "figure2a", "figure2b", "figure3", "figure4", 
    "appendix2", "appendix2decomp", "appendix3", "appendix3alt", "appendix4", "appendix4decomp"

Go ahead and generate all the figures from the distribution (source("LorenzRahutKittel_DataFigures_v3.r")).
