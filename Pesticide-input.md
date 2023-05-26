 🚧 **The pesticide extension in OpenLISEM is under initial development, it is not yet fully integrated in the main code. It is not active in the current released version of openLISEM, but can be found in the branch `lisem-pest`. Initial testing and publication are currently in progress. Currently the following features work:**
* **1D kinematic flow calculations of dissolved and particulate pesticide transport**  
* **runfile based input of pesticide choices and options**  

**The following features are planned for the second half of 2023:**  
* **intergation with 2D dynamic wave flow routing**  
* **full integration with other OpenLISEM options like channels, buildings etc.**  
* **fully functional user interface**  

***

***

To run the pesticide module of OpenLISEM-pesticide, the OpenLISEM model must already be setup for runoff and sediment simulation. The model can also run only for water and DP pesticide transport and neglect all sediment and PP pesticide dynamics. 

> 📝 because currently no user interface is available for the pesticide module, all settings must be applied through the runfile!

To activate the the pesticide module in OpenLISEM, the option ‘include pesticides’ must be activated in the runfile. The input for pesticides consist of five maps and four variables (see table below). Two maps are only required if erosion and PP transport is simulated, this depends on the option ‘[include erosion](https://github.com/vjetten/openlisem/wiki/General-process-options#erosion-processes)’ in OpenLISEM. The maps are the concentration of the pesticide in (1) DP and (2) PP of the mixing layer, the (3) concentration in PP of the deeper soil. Beside that the depth of (4) the mixing layer and of (5) the deeper soil PP profile. The variables are related to the simulated pesticide; the soil-water partitioning, the desorption rate and the mass transfer coefficient of the mixing layer. Besides that also the bulk density of the soil in the mixing layer is needed, a default value is 1500 $g\ kg^{-1}$.

Name | Description | unit | range | format | Required
-- | -- | -- | -- | -- | --
pcmixwat | DP concentration in mixing layer | mg L-1 |   | Raster map | Always
pcmixsoil | PP concentration in mixing layer | mg kg-1 |   | Raster map | Always
pcsoil1 | PP concentration in deeper soil | mg kg-1 |   | Raster map | For PP
pestmixdep | Mixing layer depth | m | 0.001 – 0.025 | Raster map | Always
pestsoildep1 | Pesticide depth deeper soil | m | 1 | Raster map | For PP
Kfilm | Mixing layer transfer rate | m sec-1 | 0 – 0.0001 | double | Always
Kr | Desorption rate | sec-1 | 0.00001 – 0.005 | double | Always
Kd | Partition between DP and PP  | L kg-1 | 1 - 100000   | double | Always
rho | Bulk density of the mixin glayer | g kg-1 | 500 - 2650 | double | Always
Pesticide name | The name of the modeled pesticide which   is used in the output | - | - | character | Always


