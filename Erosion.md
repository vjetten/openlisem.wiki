For total sediment load in overland flow and simple channel flow within OpenLISEM, the transport capacity equation by Govers (1990) is used. This equation was empirically derived from measurements, and is dependent on stream power. Hessel & Jetten (2007) applied 8 different transport capacity equations to a small catchment in the Chinese Loess plateau. This extensive test showed that the transport capacity of Govers (1990) performed best due to its small sensitivity to slope and grain size.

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
Detachment and deposition are based on the [settling velocity](https://github.com/vjetten/openlisem/wiki/Settling-Velocity) for the median grain diameter. The deposition rate is proportional to this settling velocity. 

$$dep=\ \ w_s\ B\ C$$  

with  
$B$ the flow width $(m)$  
$dep$ the deposition rate $(kg\ m^{-2}s^{-1})$  

The transport capacity represents the concentration for which the sediment deposition and detachment are equal, and the concentration is thus stable. We can use this to adapt the equation for deposition.

$$dep=\ w_sB\ min{\left(0.0,\ \left(T-C\right)\right)}$$

It can be assumed that detachment follows the same form (Rauws & and Govers, 1988), with the addition of an erosion efficiency factor when detachment takes place.

$$det=\ {\gamma\ w}_sB\ max{\left(0.0,\ \left(T-C\right)\right)}$$  

with  
$det$ the detachment rate $(kg\ m^{-2}s^{-1})$  
$\gamma$ the erosion efficiency coefficient $(-)$  

The erosion efficiency coefficient is based on soil cohesion and root strength, which provides extra soil cohesion, and is calculated based on equations by Rauws & Govers (1988).

$$\gamma=min{\left(1.0,\ \frac{1}{0.89+0.56\left(co+co_{veg}\right)}\right)}$$  

with  
$co$ the soil cohesion $(kPa)$  
$co_{veg}$ the extra soil cohesion due to vegetation $(kPa)$  

The equations by Govers where originally meant to describe rill erosion. As such, all erosion within OpenLISEM either is part of splash detachment or flow detachment in the form of rills. For the simulation of intense rainfall events, which is usually the case, sheet erosion has an insignificant magnitude when compared to rill erosion (Herweg, 1996).


==ADD SECTION ABOUT EUROSEM DETACHMENT EQUATION==