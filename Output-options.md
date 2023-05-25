<p align="center">
  <img width="782" height="226" src="https://github.com/vjetten/openlisem/blob/imgs_wiki/docs/imgs/Output_options_1.png">
</p>

## Catchment and outlet totals

The total values in mm and m3, the peak values and runoff fraction for the entire flow domain and the defined are written to the outlets. Basically this is the information that can be seen at the left hand side of [the model results page](https://github.com/vjetten/openlisem/wiki/Getting-started#the-user-interface).  
The total values of the flow domain can also be saved per timestep.  
The hydrographs and sedigraphs for each defined outlet point are saved in separate files or as columns in one large file. Discharge, water height, and in case of erosion sediment flux and sediment concetration are saved.  The area average rainfall is added as a column. Als the total domain outflow from channels and overland flow is added.  
A satellite image (or airphoto or even an image of a topographic map) can be shown as background in the model output. This can be a geotiff image in a different resolution but it is loaded on memory and occupies memory space. It has to have the same cartographic projection and bounding coordinates as the PCRaster maps.

## Units and format
Here the output can be formatted to some extent: text files are comma delimited of space/tabs between values.
A timestamp can be added to the output filenames so that scenario results can be easily recognized.  
Outlet hydrographs can be saved as separated files (with the integer number of the outlet point), or as one large file where each outlet has several columns.   
Units for flow and erosion can be chosen for the screen and file output.  
**NOTE:** erosion values are displayed as positive (detachment, added to the flow) or negative (deposition, subtracted from the flow).

<p align="center">
  <img width="682" height="237" src="https://github.com/vjetten/openlisem/blob/imgs_wiki/docs/imgs/Output_options_maps.png">
</p>