#Caching in DDG
Author: Siqing (Alex) Liu, Amherst College
Date Created: August 5, 2016
Last Edited: August 5, 2016 Alex Liu

##How To Use
To turn caching on or off, there are two functions:

``` R
ddg.cache.on()
ddg.cache.off()
```

The default is off.
Once ddg.cache is turned on, simply execute ddg.run as normal.

The first time caching is turned on for the script, it will build a cache directory. This directory is called /cache, and is located in the folder of the script file. Within /cache will be another folder with the script name appended to _cache. Within that folder you can find the cache built for this script

If ddg.cache is still turned on, then any further re-executions of the script will be compared to the pre-existing cache. If the pre-existing cache is deleted, then ddg.cache will rebuild the cache

##Inside the Cache Folder
* log.txt: This is all the console output from the process ddg.cache runs through, showing you exactly how the script was re-evaluated
* meta.txt: This shows every object loaded from or saved to cache, along with details on the objects saved to cache
* /db: This folder is where all the hashed objects are stored
  * tracking.txt: This file is used to track all the objects stored in /db
* /ddg: This folder is where all files used to compare and trace commands are stored. This includes:
  * dnodes.csv
  * edges.csv
  * pnodes.csv
  * sourced-scripts.csv

##My Attempt to Explain How ddg.cache Works
###The Basic Logic
The DDG collects an amazing amount of information on the script. However, the first problem I encountered was an accurate way to compare two scripts. 




