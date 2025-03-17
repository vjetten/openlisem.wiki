With OpenLISEM many different water retention and soil conservation measures can be simulated. These measures are often included in model scenario studies to understand and quantify the effect of the implementation of different measures on runoff, flooding and soil erosion.

In the below description we aim to simulate each measure with a process based approach. The parameters that are changed by a measure are adapted in the model input.

## Water retention measures
Water retention measures mostly influence one or more of three main processes:
1. increased infiltration
1. increased storage
1. decreased flow speed

In the section below multiple measures are described with examples and explanation how to implement these into OpenLISEM. Often other measures can be implemented by adapting the approach used for the examples below.

### Additional surface storage
A measure to reduce runoff form hill slopes is to increase the storage on the soil surface. In OpenLISEM surface storage is described with the 'random roughness' (RR - cm) which is defined as the standard deviation of roughness within a raster cell perpendicular to the slope. An example of measures to increase the surface storage can be in-furrow micro dams in potato cultivation. These micro dams increase the surface storage in a structured way. 

<<figure barbuttes>>

A method to simulate this in OpenLISEM is adjusting the RR for the additional storage. The RR is used in OpenLISEM to calculate the micro-depression storage which is corrected for slope [theory](https://github.com/vjetten/openlisem/wiki/Interception#storage)


## Soil conservation measures

**Sediment trap**: cells that trap all sediment (to simulate e.g. hedgerows or sediment traps) but not water. This uses the map `sedretmax.map`, which has the maximum sediment retention in $m^3$. The bulk density value is used to convert $kg$ deposition to $m^3$). There is no splash and flow detachment, and the water is slowed down by the Manning's n factor given in the interface. When the trap is full the Manning’s n returns to normal. 
 
**Grass strip**: defined as the width within cells with a grass strip. Be aware of diagonal LDD connections crossing corners of the grass strip when using the kinematic wave! The Manning's n of a grass strip slows down the water, 0.2 is a high value for long grass. It is assumed that grass strips have no detachment but only sedimentation. 