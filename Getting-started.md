## The origin
The OpenLISEM software is a physically-based modelling tool for hydrology, erosion and flooding at various spatial scales (plots to catchments and countries). It was initially developed as LISEM (Limburg Soil Erosion Model), and was created between 1989-1992 for the Limburg Waterboard to simulate detailed soil conservation management in the Netherlands (by Utrecht University, Wageningen University and the University of Amsterdam). The project lead was by Ad de Roo, who also developed Lisflood the basis for the [EFAS](https://www.efas.eu/en/european-flood-awareness-system-efas) model.

LISEM was developed to predict effects of on-site conservation management (conservation tillage, mulching, grass strips and intercropping), and off-site measures. Based on this around 250 storm water buffers were designed to mitigate flooding and erosion problems in the hill area of Limburg. The LISEM model was already integrated in a GIS, it was written in a scripting language that later became [PCRaster](https://pcraster.geo.uu.nl/).

## Historical development

Over the years the LISEM model has been continuously developed. And it is applied in many studies and projects all over the world. In the early years after it initial release two things saved it from an early demise! From 1998 a windows 95 interface was available which improved the usability a lot, besides that the GIS scripting language was further developed to PCRaster by the Geosciences group of Utrecht University. Further development of the model was often project driven.

Between 2001 and 2011 more processes where included in the model. These were: crusting of the soil surface, snowmelt, nutrients, gullies, surface roughness dynamics and pesticide dynamics. Not all of these features were fully developed and only some of these still remain in the current OpenLISEM.

Between 2011 and 2012 LISEM was transfered to OpenLISEM! The model became open source and was completely redesigned in C++. In the following years OpenLISEM was further developed by adding 2D flood modelling, during the UNHabitat project in Kampale Uganda, this was based on the FULLSWOF code by Delestre et. al (2009). In 2015 and 2016, also runoff and sediment dynamics were modelled in 2D in stead of the traditional 1D kinematic wave solution, this work was doen by Bastian vd Bout. This improvements finally resulted in the LISEMHAZARD branch which was further developed to the [Lisem Integrated Spatial Earth Modeller](https://lisemmodel.com) (LISEM). From 2021 onwards a continuous mode was added to the OpenLISEM model, including evapotranspiration and groundwater flow, this was developed for the India CWC project.

One of the latest developments, which is still under construction, is the addition of dissolved and particulate pesticide dynamics in OpenLISEM (2023).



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