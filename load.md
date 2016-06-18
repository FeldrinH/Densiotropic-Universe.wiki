**load** *filePath*

* *filePath* - Relative or absolute path of the save location with file extension. (A relative path can be simply a file name)

Loads a text file, and executes each line of text as a command.  
If unmodified [[save]] file is loaded, does not change current light field and does not remove current emitters, only adds emitters from file and changes held emitter to last emitter added.