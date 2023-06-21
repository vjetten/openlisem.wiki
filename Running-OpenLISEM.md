# Run OpenLISEM with the user interface

🚧 add information here

# OpenLISEM from the command line

In some cases it is required to run OpenLISEM multiple times. For example for sensitivity or uncertainty analyses or for auto-calibration. This can be automated by running OpenLISEM from the command line. Two option exist; a batch mode including the graphical user interface (GUI) and a version without GUI. The last option is designed to work on systems without a graphical interface, for example high performance computing systems.
All settings which can be set in the GUI are stored in a runfile. To make sure the command line execution of OpenLISEM works smoothly we advise to first run the model from the GUI. If this works and the results are within expectations the runfile can be loaded from the command line.

In the default batch mode, OpenLISEM will automatically open the user interface for each run. When the `-ni` option is used, only minor run information is shown in the command line application.

To load a `.run` file from a command line application, use the following command:
```
Lisem [-ni] -r runfilename.run
```
`-r`    required     provide the runfile name (including full path and extension)  
`-ni`   optional     use OpenLISEM without GUI
