OpenLISEM needs a minimum of 24 maps depending on the input options selected in the interface such as
special surfaces, sediment modelling, and 2-layer sediment transport.
In theory these maps can be derived from 5 base sources:
1. Rainfall
1. Topography
1. Land use/cover
1. Soil type
1. Infrastructure  

Most sources of data such as remote sensing, and public databases in both vector and raster form, can
be transformed to usable input for the OpenLISEM model. The usage of the [PCRaster GIS](), which is helpful
with this process, will be described later. In this section all input maps, and their required formats will be
described.
The spatial input data for OpenLISEM can be structured as follows:  
1. Topography related maps
2. Rainfall and snowmelt maps
3. Surface cover maps
4. Soil surface maps
5. Infiltration related maps
6. Erosion/deposition related maps
7. Channel maps
8. Tile drainage maps

# Content
1. [Input options](https://github.com/vjetten/openlisem/wiki/Input-options)
    * [Database folders](https://github.com/vjetten/openlisem/wiki/Input-options#database-folders)
    * [Simulation times](https://github.com/vjetten/openlisem/wiki/Input-options#simulation-times)
1. [Output options](https://github.com/vjetten/openlisem/wiki/Output-options)
    * [Catchment and outlet totals](https://github.com/vjetten/openlisem/wiki/Output-options#catchment-and-outlet-totals)
    * [Units and format](https://github.com/vjetten/openlisem/wiki/Output-options#units-and-format)
    * [Maps and mapseries](https://github.com/vjetten/openlisem/wiki/Output-options#maps-and-mapseries)
1. [General process options](https://github.com/vjetten/openlisem/wiki/General-process-options)
    * [Overland flow](https://github.com/vjetten/openlisem/wiki/General-process-options#overland-flow)
    * [Erosion Processes](https://github.com/vjetten/openlisem/wiki/General-process-options#erosion-processes)
    * [Channels/Rivers](https://github.com/vjetten/openlisem/wiki/General-process-options#channels--rivers)
    * [Infrastructure](https://github.com/vjetten/openlisem/wiki/General-process-options#infrastructure)
1. Meteorological input
    * Rainfall
    * Evapotranspiration
    * Snowmelt
1. Catchment & topography
1. Interception processes
1. Infiltration
    * Impermeable
    * 2 layer
    * Compacted areas
    * Crusts
    * Swatre
1. Surface flow
    * Flooding
    * 2D flow settings
1. Erosion
    * Splash detachment
    * Flow detachment
    * Conservation measures
1. Calibration
1. Pesticides