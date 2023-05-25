== image ===

The erosion options are divided in splash detachment and flow detachment and transport, and conservation measures.

## Splash detachment [📖 ](https://github.com/vjetten/openlisem/wiki/Splash-detachment)

**Rainfall kinetic energy**
The equations describe non-linear relations between rainfall intensity I $(mm\ h^{-1})$ and kinetic energy $(J\ mm^{-1})$:  
* A negative exponential equation with average global parameters (van Dijk 2002).
* A USLE type equation with parameters as found in the EUROSEM model (Morgan et al., 1998). 
* A decreasing power law (Sanchez, 2012).

**Splash delivery** is the fraction of sediment splashed from dry parts in a cell to ponded areas in a cell. The division of dry and ponded parts is calculated from the surface roughness and water height. 

**Splash equation** : In openLisem aggregate stability is the median drop size to halve an aggregate (Lowe test): higher stability means less detachment. In Eurosem Aggregate stability is the opposite: it is the sediment delivery in $(g J^{-1})$. Higher values mean more detachment!

## Flow detachment and transport [📖 ](https://github.com/vjetten/openlisem/wiki/Detachment-&-Deposition)

For settling velocity [📖 ](https://github.com/vjetten/openlisem/wiki/Settling-Velocity) the default choice is a combination of Stokes and Zanke, the alternative is an equation by Zhiyao et al 2008.

**Soil strength parameters**  
Detachment efficiency is a value from 0 - 1 multiplied with the detachment rate (depends on soil cohesion in kPa). 0 gives no flow detachment, 1 gives max flow detachment. openLISEM is very sensitive to the efficiency. Generally, equation 1 gives the most detachment and equation 2 the lowest detachment.
1.	Y = 1.0/(0.89+0.56*Cohesion) (original LISEM model, for silty loams)
2.	Y = 0.79*exp(-0.85*Cohesion) (EUROSEM model)
3.	Y = 1.0/(2.0*Cohesion) (Morgan, Morgan and Finney model)

> 📝 a negative cohesion value in `coh.map` or `chancoh.map` gives zero detachment (useful for concrete channels for instance), but deposition and transport are allowed.



**Two phase sediment transport**
Sediment  simulated in two layers: suspended and bedload. Transport capacities can be different for each layer, see below. The water depth is divided into a bedload layer depth and a suspended layer depth. Suspended transport is based on the D50 (median) value of the grainsize distribution, bedload on the upper D90 (upper 90% grainsize). Detachment and deposition are reported as the sum of the two.
For the channel and the surface flow (overland flow and flood) the transport capacities and turbulence parameters can be selected separately.
     Bed load transport capacity equation:
     1-Van Rijn Simplified (2007)
     2-Van Rijn Full (1984)
     Suspended load transport capacity:
     0-Govers et al. (1990)
     1-Van Rijn Simplified (2007)
     2-Van Rijn Full (1984)

## Conservation measures
Sediment trap: cells that trap all sediment (to simulate e.g. hedgerows or sediment traps) but not water. This uses the map "sedretmax.map", which has the maximum sediment retention in m3. The bulk density value is used to convert kg deposition to m3). There is no splash and flow detachment, and the water is slowed down by the Manning's n factor given in the interface. When the trap is full the Manning’s n returns to normal.
Grass strip: defined as cells with the width of a grass strip. Be aware of diagonal LDD connections crossing corners of the grass strip when using te kinematic wave! The Manning's n of a grass strip slows down the water, 0.2 is a high value for long grass. It is assumed that grass strips have no detachment but only sedimentation. 
