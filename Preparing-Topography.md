◀️ 

From the digital elevation model, several topography related maps can be created. 

## The LDD map
A first necessary step is the creation of a local drainage direction map. This map links cells by providing each cell with a local
drainage direction. The value 5 is reserved for pits (catchment outlets).

<p align="center">
  <img width="229" height="224" src="https://github.com/vjetten/openlisem/blob/imgs_wiki/docs/imgs/prepare_topo_ldd.png">
</p>

The creation of a Local drainage direction map can be done with the following code:

> `ldd.map = lddcreate(dem*mask, 1e20,1e20,1e20,1e20)`

For more information see the [`lddcreate()`](https://pcraster.geo.uu.nl/pcraster/4.4.0/documentation/pcraster_manual/sphinx/op_lddcreate.html) documentation.

By choosing an arbitrary high value (such as 1e20) for the 2nd trough 5th argument, the entire DEM will be connected into one catchment. By decreasing for example the “maximum local depression outflow depth”, local depressions above a certain depth can be kept. Important to note is that the pit removal is only temporarily applied in order to create the LDD map. The function `lddcreatedem()` takes identical arguments, but applies the pit removal to the elevation map. The output of both the `lddcreate()` and `lddcreatedem()` functions is furthermore influenced by a global
variable. When `-–lddin` is specified, only a single catchment may end at the DEM boundary. When `--lddout` is specified, the subcatchment process for catchments at the boundary of the DEM is done identical to the process for normal subcatchments. For [channels a separate LDD is needed]()

## Channel LDD
To create a channel LDD, a channel mask is needed. This can be created with three methods: Digitizing, Stream order and flow accumulation.  Digitizing can be done with a vector GIS package. After the channel route is traced, this path can be converted to raster format.  
To create a mask by minimum stream order, use the following code:

> `streamorder.map = streamorder(ldd.map)`  

The resulting stream order map indicates for each cell, how many confluences have, at least, preceded the current cell within all branches. The first cell in a local drainage direction link thus always has a stream order of 1. An example of a streamorder map and a derived channel mask are given in the figure below.

<p align="center">
  <img width="548" height="251" src="https://github.com/vjetten/openlisem/blob/imgs_wiki/docs/imgs/prepare_ldd_streamorder.png">
</p>

Another method of creating a channel mask is by using accumulated flux. To create a mask by accumulated flux, use the following code:

> `accuflux.map = accuflux(ldd.map,1)`

This map represents the water volume that passes through a cell, when 1 mm of rainfall falls on every cell, and all water is routed through the local drainage direction. To obtain a channel mask set an appropriate threshold. This threshold should result in a channel map comparable to the
real route. This can be checked with aerial photographs. An example of an accumulated flux map and a derived channel mask are given below.

> `chanmask.map = if(accuflux.map > x, 1)`

<p align="center">
  <img width="518" height="232" src="https://github.com/vjetten/openlisem/blob/imgs_wiki/docs/imgs/prepare_ldd_accuflux.png">
</p>

To create a channel local drainage direction, the obtained mask must be in the correct format. All non-channel cells should contain a missing value indicator, and the channel cells should contain a 1. To do this use the following code:

> `chanmask.map = scalar(if(chanmask.map,1.0))`

Then use the lddcreate function on the masked DEM:

> `channelldd.map = lddcreate(dem*chanmask, 1e20,1e20,1e20,1e20)`

## Gradient

## Outlet & Outpoints
