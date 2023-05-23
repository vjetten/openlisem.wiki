For sediment transport and erosion there are three main processes: detachment, deposition and transport. Sediment detachment can occur either by [splash detachment](https://github.com/vjetten/openlisem/wiki/Splash-detachment) by raindrops or throughfall, or by [flow detachment](https://github.com/vjetten/openlisem/wiki/Detachment-&-Deposition) from surface runoff. If [sediment is transported](https://github.com/vjetten/openlisem/wiki/Sediment-transport) or deposition occurs depends on the [transport capicity](https://github.com/vjetten/openlisem/wiki/Transport-capacity) of the flow and the concentration of suspended sediment in the runoff water.



While the overland (Gover and Hairsine & Rose) transport capacity was derived from data for overland flow, the channels within OpenLISEM can also use these equations. For larger catchments, the channels do however no longer classify as overland flow, and the empirical relation does not describe the channel sediment transport capacity well. [Diffusion]() of sediment in overland flow is furthermore assumed to be insignificant because of the small water height compared to cell sizes. Within channels or flooded areas, the water height can however be high enough to allow for substantial diffusion of sediment. In order to overcome these problems, a [2 layer sediment transport model]() was added for the channels and flood water.  


