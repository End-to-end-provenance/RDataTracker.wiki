## Hashtable.json
RDataTracker builds up a hashtable over time in the form of hashtable.json, which can be used to check the hashes of files read and written by R scripts run by the user. This hashtable is created and modified in the .ddg directory in the user's home directory. If the program cannot access or create this directory, it instead will write the hashtable to the current working directory.
Additionally, each time the hashtable is written to, any previous entries in the hashtable with the same ddg path as new entries will be overwritten. This is because if there are previous entries with the same ddg path as new entries, the ddg information for the old entries will have been overwritten.

# The Hashtable
When the user runs a script, an entry in the hashtable is generated for each file node in the script. Each of these entries contains the following information:
* The path to the file that is being read or written.
* The path to the ddg associated with the file.
* The path to the node associated with the file.
* The node number of the associated node.
* The md5 hash of the file, as calculated by R's md5sum function in the tools library.
* A string that indicates whether the file was read by the script or written to by the script.
* The timestamp of the file.

# When the Hashtable Will be Modified
* The hashtable is created or modified whenever the function ddg.run is used. This functionality can be disabled by adding the argument save.hashtable = FALSE to ddg.run.
* By default, the hashtable is not created or modified when the user specifically calls the ddg.save function. This can be overridden by adding the argument save.hashtable = TRUE for ddg.save.
* The hashtable will not be modified during the debugging process.

# Demonstration
* [This video briefly demonstrates hashtable creation and settings.](https://youtu.be/a6jDAoMHXo0)