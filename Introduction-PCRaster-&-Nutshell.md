[PCRaster](https://pcraster.geo.uu.nl/) is a software for environmental modelling. It ss a collection of software targeted at the development and deployment of spatio-temporal environmental models. PCRaster is not developed to be a full-blown raster GIS. It lacks functionality for digitising, plotting and other typical GIS tasks. A user interface for PCRaster is available in [Nutshell](https://github.com/vjetten/NutShell/releases/tag/NutShell), the adds some functionality like displaying maps and manual editing of raster maps. For installation and setup of both programs see the [quick start](https://github.com/vjetten/openlisem/wiki/Getting-started#setup--installation).

**Nutshell User interface** 

The user interface of Nutshell consists of three main parts:
* The command window  
* The model Editor (script editor)  
* The explorer window  

<p align="center">
  <img width="563" height="338" src="https://github.com/vjetten/openlisem/blob/imgs_wiki/docs/imgs/nutshell_interface2.png">
</p>

Note that the working folder of the explorer window and the command window are not the same. The explorer window is controlled from the file structure on the bottom left of the interface, while the working folder of the command window is displayed on top. The current explorer directory can easily be set as the command window directory by pressing the button left from the displayed directory.  
The explorer window provides an easy method of displaying both regular PCRaster maps and time series of maps with Aguila. Double clicking any recognized map or timeseries of maps will automatically open this in Aguila. Timeseries of maps are furthermore displayed in blue, with only the first map of the timeserie visible within the explorer structure. When two files are selected, of which one is the digital elevation model, a single button press opens both maps in 3D drape style.
The model editor shows a currently opened PCRaster script file. These script files can be run by the pcrcalc application by using the play, pause and stop buttons at the top of the model editor.


