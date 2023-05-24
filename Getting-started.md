# Contents of the quick start

* [Setup & Installation](https://github.com/vjetten/openlisem/wiki/Getting-started#setup--installation)
* [The user interface](https://github.com/vjetten/openlisem/wiki/Getting-started#the-user-interface)
* [Required input](https://github.com/vjetten/openlisem/wiki/Getting-started#required-input)
* [Output & results](https://github.com/vjetten/openlisem/wiki/Getting-started#output--results)

A more extensive guide to using OpenLISEM, and detailed explanation of all parts of the model can be found in the [manual](). Throughout the quick start we link to sections of the manual were applicable.


## Setup & Installation

To use OpenLISEM, the model has to be installed on your system, and some other software is required for a full use of the model. The OpenLISEM model is available as an executable program for Windows (64-bit), and can be [compiled]() both under Windows and Linux systems. The OpenLISEM model uses the PCRaster GIS environment for input and output maps. To work with this PCRaster and user interface, Nutshell, is available. The easiest way to use PCRaster is by installing it through a conda environment on your system. Besides this minimal installation, a dedicated GIS program is usefull for database preparation, for example the opensource [QGIS](https://qgis.org/en/site/).

Follow the steps below to setup your PC:

1. install miniconda
1. install PCRaster software with miniconda
1. download and install Nutshell
1. download and install OpenLISEM



[OpenLISEM](https://github.com/vjetten/openlisem/releases/tag/openLisem)

## The user interface


The main interface of the software shows the model settings.

==image 1===

Here, the model controls, process settings and output settings are visible. When opening the map database, an overview of required input maps is available. Double-clicking a map name allows you to select a file, although it is usually easy to use the default filenames. The lighter text indicates an input map is not required for the simulation, as the relevant process has not been activated. Input maps are usually constructed using a geo-spatial scripting tool such as PCRaster+Nutshell or the new LISEM software. All input maps must be of identical rows and columns, but might be of any format supported by GDAL (.map, GeoTiff, ascii, etc..).

==image 2==

When the simulation is running, real-time output can be visualized in the simulation tab. Here, hydrological statistics of the simulation are provided in catchment-average mm equivalent. Additionally, a spatial view of many model variables can be shown, such as infiltration, flow heights, flow velocities and soil loss.

==image 3==

When viewing soil loss, a spatially-distributed balance between erosion and deposition due to splash and flow erosive processes is shown. 

==image 4==

For specified points in the simulation, such as channel outlets or bridges, a discharge curve (hydrograph) can be viewed during the simulation. 

==image 5==

## Required input

## Output & results