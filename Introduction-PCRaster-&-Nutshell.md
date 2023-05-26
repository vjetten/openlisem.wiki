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

**PCRaster commands in Nutshell**

A PCRaster command can be executed in the the command window of NutShell. A command will be executed in the map directory the is selected above the command window. For preparation of openLISEM three command groups are important:
* map format transformation
* making new maps
* raster calculations

_Map format transformation_  
The format of PCRaster maps is `.map`, but often input maps like a DEM have different formats, like `GeoTIFF` of `ASCII`. In PCRaster functions exist to transform maps between `ASCII` and `map` format with [`asc2map`](https://pcraster.geo.uu.nl/pcraster/4.4.0/documentation/pcraster_manual/sphinx/app_asc2map.html#index-0):

> `asc2map --clone mask.map -a  input.asc result.map`

with  
`--clone` - a command to link a base map with the same extent as the transformed map, this is always needed in PCRaster!  
`mask.map` - the 'clone' map, one of the maps you need to make at the start of each PCRaster project.  
`-a` - this command assumes the first 6 rows of the input file to contain extent information of the map for other options see the documentation.  
`input.asc` - the input `ASCII` file, can also have `.txt` extension.  
`result.map` - the map in the PCRaster format.  

The function also exists the other way round; [`map2asc`](https://pcraster.geo.uu.nl/pcraster/4.4.0/documentation/pcraster_manual/sphinx/app_map2asc.html#index-0).

_Making new maps_  
The function to make new maps is [`mapattr`](https://pcraster.geo.uu.nl/pcraster/4.4.0/documentation/pcraster_manual/sphinx/app_mapattr.html#index-0). In the openLISEM workflow this is mainly usefull to produce the base 'clone' map. This can be done by knowing the extent, origin and cellsize of your input data. All maps you will make, and all input maps from other sources will need to have exactly the same extent! To make a new map:

>`mapattr -s -R 19 -C 68 -B -P yb2t -x 12 -y -14.02 -l 0.8 clone.map`

for all the options, please consult the PCRaster documentation: [`mapattr`](https://pcraster.geo.uu.nl/pcraster/4.4.0/documentation/pcraster_manual/sphinx/app_mapattr.html#index-0).

_Raster calculations_  
This is the main use of PCRaster and is executed by starting a command with [`pcrcalc`](https://pcraster.geo.uu.nl/pcraster/4.4.0/documentation/pcraster_manual/sphinx/app_pcrcalc.html). As simple map calculation can be done by e.g.:

>`pcrcalc new.map = channelwidth.map * 2`  

This command will create a new map with value 2 time the input `channelwidth.map`. Many more extensive uses are [available](https://pcraster.geo.uu.nl/pcraster/4.4.0/documentation/pcraster_manual/sphinx/operations.html) including operations to produce all type of input maps for openLISEM, two important operations are: [`lddcreate()`](https://pcraster.geo.uu.nl/pcraster/4.4.0/documentation/pcraster_manual/sphinx/op_lddcreate.html) and [`lookupscalar()`](https://pcraster.geo.uu.nl/pcraster/4.4.0/documentation/pcraster_manual/sphinx/op_lookup.html). `lddcreate()` is used to prepare the [catchment maps 🔨 ](https://github.com/vjetten/openlisem/wiki/Preparing-Topography#the-ldd-map).

### lookup

The `lookupscalar()` command is used to combine a base map of for example land use of soil type, with values of variables that are explained by this. To prepare the land use properties, a land use type unit map and a land use properties table are needed. Using the `lookup` command, a unit map can be used to read a table for an entire map:

> `propertymap = --matrixtable lookupscalar(property.tbl, column, unit.map)`  

with  
* `--matrixtable` - a global option that allows the use of 2-dimentional tables.
* `property.tbl` - 2D table of soil properties. Row represents land use type, Column represents variable.  
* `column` - The column which is read from the table (determines the read property).  
* `unit.map` - The soil type unit map.  

An example of a `property.tbl` is given below:

(note that the   file only    contains data, and not the text) | nr | Random    Roughness | Manning's    n | Plant   Height | Cover
-- | -- | -- | -- | -- | --
| - | - | cm | - | m | -
| - | 0 | 1 | 2 | 3 | 4
Densely Vegetated Farming | 1 | 1.0 | 0.03 | 1.0 | 0.8
Eroded Agricultural Land | 2 | 0.7 | 0.03 | 0.5 | 0.5
Flatland Intensive Farming | 3 | 1.0 | 0.03 | 1.0 | 0.8
Grasslands | 4 | 0.5 | 0.10 | 0.2 | 1.0
Grasslands and Open Wood | 5 | 0.5 | 0.10 | 0.2 | 1.0

