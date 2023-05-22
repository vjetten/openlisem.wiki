# Welcome to the OpenLISEM wiki

**note: (2023-05-22) This wiki is currently under initial development and not yet complete!**

The Open Limburg Soil Erosion Model (OpenLISEM) is a physically based numerical model with the purpose of event based runoff, flooding and erosion modelling on a catchment scale. LISEM uses a square grid to solve both cell specific processes, and the differential equations governing flow. 
The main features of LISEM are:
* Runoff flow
* Channel flow
* Channel flooding
* Erosion (splash and flow detachment)
* Sediment transport

OpenLISEM will run with practically any dataset it is given, which is however not a guarantee for good results. The user is assumed to be familiar with the physical meaning of the input maps, and unrealistic combinations of input values will therefore not be detected, but used as presented.

Emphasis is put on detail: characteristic about the model is the capacity to handle sub-gridcell surface properties (Figure 1). A gridcell can contain a bare soil, crusted/compacted soil, vegetated surface, a road, a house and a channel. These surface characteristics are supplied in separate layers as fractions of the total cell area. The base layer is formed by the soil surface with its hydrological characteristics and the user supplies additional maps that trigger additional hydrological processes in the model. The presence of a vegetation will, for example, result in interception on a part of the gridcell. The presence of a house will result in roof storage and a partly impermeable surface, and a road will have sedimentation but no infiltration or erosion. 

<p align="center">
  <img width="594" height="345" src="https://github.com/vjetten/openlisem/blob/imgs_wiki/docs/imgs/surface%20fractions.png">
</p>


## Contents of this wiki
This wiki is setup in three major sections:
1. [Theory](https://github.com/vjetten/openlisem/wiki/Theory) : here all background theories which are used in the model are explained in detail.
1. [Using OpenLISEM] : explanation to using OpenLISEM and creating a input dataset is given here.
1. [Contributing to OpenLISEM] : here you can find information about how to contribute, planned development and known bugs

**DISCLAIMER**  
_No warranties, expressed or implied, are made that the computer programs described in
this publication are free from errors or are consistent with any particular standard of
programming language, or that they will meet a user's requirement for any particular
application._

