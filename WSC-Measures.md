With OpenLISEM many different water retention and soil conservation measures can be simulated. These measures are often included in model scenario studies to understand and quantify the effect of the implementation of different measures on runoff, flooding and soil erosion.

## Water retention measures



## Soil conservation measures

**Sediment trap**: cells that trap all sediment (to simulate e.g. hedgerows or sediment traps) but not water. This uses the map `sedretmax.map`, which has the maximum sediment retention in $m^3$. The bulk density value is used to convert $kg$ deposition to $m^3$). There is no splash and flow detachment, and the water is slowed down by the Manning's n factor given in the interface. When the trap is full the Manning’s n returns to normal. 
 
**Grass strip**: defined as the width within cells with a grass strip. Be aware of diagonal LDD connections crossing corners of the grass strip when using the kinematic wave! The Manning's n of a grass strip slows down the water, 0.2 is a high value for long grass. It is assumed that grass strips have no detachment but only sedimentation. 