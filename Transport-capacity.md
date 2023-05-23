For total sediment load in overland flow and channel flow within OpenLISEM, the transport capacity of the flow defines the amount of transport. In OpenLISEM multiple equations are available to calculate the transport capacity for overland flow or channel flow. The various equations are:

* Overland suspended sediment transport
    * [Govers]()
    * [Hairsine and Rose]()
* [Sediment transport in channels](https://github.com/vjetten/openlisem/wiki/Two-Layer-sediment-transport)
    * [Van Rijn]()
    * [Engelund and Hansen]()
    * [Bedload transport]()

equation by Govers (1990) is used. This equation was empirically derived from measurements, and is dependent on stream power. Hessel & Jetten (2007) applied 8 different transport capacity equations to a small catchment in the Chinese Loess plateau. This extensive test showed that the transport capacity of Govers (1990) performed best due to its small sensitivity to slope and grain size.

$$T=\rho_s\ c\ \left(\omega\ -\ \omega_{cr}\right)^d$$  
with  
$\omega$ the stream power $(m\ s^{-1})$  
$\omega_{cr}$ the critical stream power $(m\ s^{-1})$$  
$\rho_s$ is the density of the sediment material $(kg\ m^{-3})$  
and  

$$c={\frac{{(D}_{50}+\ 5)}{0.32}}^{-0.6}$$  

$$d={\frac{{(D}_{50}+\ 5)}{300}}^{0.25}$$
  
with  
$D_{50}$ the median grain diameter $(m)$  