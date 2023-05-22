Splash detachment is the process were incoming precipitation detaches soil on impact with the soil surface, due to its kinetic energy. In the case of a large rainfall event, the magnitude of this form of detachment is insignificant when compared to the flow detachment. For smaller rainfall events, this form of erosion makes a distinct difference. The rainfall intensity that remains after interception is used for splash detachment. Using splash tests the following general equation has been derived (unpublished data).

$$dep_{splash}=\ \left(\frac{2.82}{A_s}\ Ke\ e^{\left(-1.48\ h\right)}\ +\ 2.96\right)P_h\frac{A}{dt}$$

with  
$dep_{splash}$ the splash deposition rate $(kg\ m^{-2}s^{-1})$  
$A_s$ the aggregate stability, median number of drops to decrease the aggregate mass by 50% $(-)$  
$Ke$ the kinetic energy of the rainfall $(\ J\ m^{-2}\ {mm}^{-1})$  
$P_h$ the rainfall or throughfall $(mm)$  
$A$ the surface area where the splash detachment takes place $(m^2)$  

An increasing water height causes splash detachment to decrease since the kinetic energy of the rainfall dissipates in the layer of water. The inverse exponential dependency of splash detachment on the water height accomplishes this effect. The kinematic energy of the incoming water is calculated separately for rainfall and throughfall.

$$K_{e,r}=\ 8.95+8.44\ Log\left(P_h\right)$$  

$$K_{e,t}=15.8\ \sqrt{h_{veg}}-5.87\$$

with  
$h_{veg}$ the vegetation height $(m)$  
$K_{e,r}$ the kinetic energy of direct rainfall $(\ J\ m^{-2}\ {mm}^{-1})$  
$K_{e,t}$ the kinetic energy of the throughfall from the vegetation $(\ J\ m^{-2}\ {mm}^{-1})$  

The ponded area, which is calculated using [the micro depression storage](https://github.com/vjetten/openlisem/wiki/Interception), is used to calculate a dry splash detachment, and a wet splash detachment. This changes the $P$ and $A$ for both these surfaces. 

$$P_{ponded}=f_p\ P$$
$$A_{ponded}=f_p\ A$$
$$P_{nonponded}={(1-f}_p)\ P$$
$$A_{nonponded}={(1-f}_p)\ A$$

with  
$P_{ponded}$ the rainfall on ponded surfaces $(mm)$  
$A_{ponded}$ the area on ponded surfaces $(m^2)$  
$P_{nonponded}$ the rainfall on non-ponded surfaces $(mm)$  
$A_{nonponded}$ the area on non-ponded surfaces $(m^2)$  
$f_p$ the fraction of the cell that is covered by ponds $(-)$  

The effective water heights for non-ponded areas is thus 0, and this water volume is diveded over the ponded area of a cell. Finally the total splash detachment is taken from the cell’s soil layer. Other surfaces such as compacted soil, crusted soil and roads are taken into account to show no splash detachment. They similarly cause a change in both $A$ and $P$.

$$P_{nonroad}=\left(1-f_{road}\right)\ P$$
$$A_{nonroad}=\left(1-f_{road}\right)\ A$$

with  
$P_{nonroad}$ the rainfall on non-road surfaces $(mm)$
$A_{nonroad}$ the area on non-road surfaces $(m^2)$
$f_{road}$ the fraction of the cell that is covered by roads $(-)$