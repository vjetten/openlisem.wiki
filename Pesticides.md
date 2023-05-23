**NOTE: The pesticide extension in OpenLISEM is under initial development, it is not yet fully integrated in the main code. And initial testing and publication are currently in progress. Currently the following features work:**
* **1D kinematic flow calculations of dissolved and particulate pesticide transport**  
* **runfile based input of pesticide choices and options**  

**The following features are planned for the second half of 2023:**  
* **intergation with 2D dynamic wave flow routing**  
* **full integration with other OpenLISEM options like channels, buildings etc.**  
* **fully functional user interface**  


***


### Dissolved and particulate pesticide transport

The transport of dissolved pesticides is described conceptually by different models, in OLP we base our equations on the model as described by Havis et al. (1992) which is also applied in previous modelling studies (Havis et al., 1992; B. A. Joyce et al., 2008; Lefrancq, 2014). In addition we will model the transport of particulate pesticide based on a the sorbed concentration in the mixing layer in combination with the entrainment of particles (Shi et al., 2011) as modelled by the soil erosion model OpenLISEM. To simulate the interactions between the soil water and runoff a distributed mixing layer approach is used (Havis et al., 1992). The long-term degradation and concentration estimation in the mixing layer is not included in the model. The model must be initialized with the concentrations and partitioning of the pesticide in the mixing layer at the start of the rainfall event  . At each point in time and space during a rainfall runoff event, four concentrations in respective control volumes   are relevant for the transport of pesticides in dissolved (DP) and particulate (PP) phase:

* The dissolved concentration in the runoff water $(C_{rw}, mg m^{−3})$  
* The dissolved concentration in the soil water in the mixing layer $(C_{mw}, mg m^{−3})$  
* The sorbed  concentration in the soil matrix in the mixing layer $(C_{ms}, mg kg^{−1})$
* The sorbed concentration in the suspended sediment in the runoff water $(C_{rs}, mg kg^{−1})$

Together with the mass or load in each control volume the concentrations can also be expressed as a flux. Pesticides are transported both by fluxes of water and sediment as well as by chemical transport from the mixing zone (Havis et al., 1992; B. A. Joyce et al., 2008). The water related pesticide fluxes are (1) infiltration through the mixing layer to deeper soil and (2) dissolved phase overland runoff, for sediments there is (3) erosion and deposition which can remove or add PP pesticide to the mixing layer and (4) suspended sediment flow which transports the pesticides sorbed to sediment particles, downstream. The chemical transport consists of (5) the adsorption and desorption processes between dissolved and sorbed pesticides within the mixing layer , as well as (6) transfer of pesticides by diffusion, convection and turbulent mixing between the mixing layer and the runoff water (B. A. Joyce et al., 2008). The thickness of the mixing layer  is defined as the depth of interaction between the soil and turbulent overland flow (Havis et al., 1992).   The exact physical and chemical processes in the mixing layer are highly complex and it is simplified as a finite, steady and completely mixed reactor (Havis et al., 1992; Shao et al., 2021). Contrary to the conceptualization of Havis et al. (1992) we do not include dissolved pesticide concentrations in the precipitation but assume that this is neglectable. The figure below shows the conceptualization of this model with the governing processes, which is described with the following equations. 

For the concentration in runoff water:

$$\frac{\delta C_{rw}Q}{\delta x}\cdot\frac{\delta C_{rw}A}{\delta t}=\frac{\left(K_{film}\cdot\left(C_{mw}-C_{rw}\right)-q_{inf}\cdot C_{rw}\right)}{z_w}$$

with  
$C_{rw}$ is the dissolved concentration of pesticides in the runoff water $(mg\ m^{-3})$  
$Q$ the discharge of runoff water ${(m}^3\ {sec}^{-1})$  
$A$ the cross-sectional area of the flow $\left(m^2\right)$  
$x$ is distance in the direction of runoff $\left(m\right)$  
$t$ is time $\left(sec\right)$  
$K_{film}$ the transfer rate of the mixing layer $\left(m\ {sec}^{-1}\right)$  
$C_{mw}$ the dissolved concentration of pesticides in the mixing layer $(mg\ m^{-3})$  
$q_{inf}$ the infiltration rate $\left(m\ {sec}^{-1}\right)$  
$z_w$ the water height $(m)$.

For the dissolved concentration in the mixing layer: 

$$\theta\cdot z_m\frac{\delta C_{mw}}{\delta t}=K_{film}\cdot\left(C_{mw}-C_{rw}\right)-q_{inf}\cdot\left(C_{mw}-C_{rw}\right)-k_r\left(K_d\cdot C_{mw}-C_{ms}\right)$$

with  
$\theta$ the soil porosity ${(m}^3\ m^{-3})$  
$z_m$ the depth of the mixing layer $\left(m\right)$  
$k_r$ the desorption rate of the pesticide ${(sec}^{-1})$  
$K_d$ the soil water partitioning coefficient $(L\ {kg}^{-1})$  
$C_{ms}$ the sorbed concentration of pesticides in the mixing layer $(mg\ m^{-3})$.  

For the sorbed concentration in the mixing layer:  

$$\frac{\delta C_{ms}}{\delta t}=k_r\left(K_d\cdot C_{mw}-C_{ms}\right)-\frac{\left(S_e\cdot C_{ms}+S_d\cdot C_{rs}\right)}{z_m\cdot \rho_b}$$

with  
$S_e$ the erosion rate $(kg\ {sec}^{-1}\ m^{-2})$  
$S_d$ the deposition rate $(kg\ {sec}^{-1}\ m^{-2})$    
$\rho_b$ the soil bulk density $(kg\ m^{-3})$  

For the sorbed concentration in suspended sediment:

$$\frac{\delta C_{rs} Q_s}{\delta x} \cdot S_c \frac{\delta C_{rs} A}{\delta t}=\frac{\left(S_e \cdot C_{ms}+S_d \cdot C_{rs}\right)}{z_w}$$

with 
$S_c$ the suspended sediment concentration in the runoff $(kg\ m^{-3})$.


<p align="center">
  <img width="1280" height="720" src="https://github.com/vjetten/openlisem/blob/imgs_wiki/docs/imgs/conceptual_model_pesticides.png">
</p>