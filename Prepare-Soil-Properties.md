To prepare the soil properties, a soil type unit map and a soil properties table are needed. Similar to the land use properties, the [`lookupscalar()`](https://github.com/vjetten/openlisem/wiki/Introduction-PCRaster-&-Nutshell#lookup) function can be used to create maps with soil properties.

<p align="center">
  <img width="597" height="300" src="https://github.com/vjetten/openlisem/blob/imgs_wiki/docs/imgs/prepare_soil_input.png">
</p>

The soil physical values in the table come from a software package [SPAW](https://hrsl.ba.ars.usda.gov/soilwater/Index.htm) (Saxton et al., 2005).  Saxton and Rawls (2006) created pedotransfer functions for all soil samples in the USDA databases, to transform texture information to soil physical parameters. Besides their data, median grain sizes are needed. These can be estimated from the USDA soil classification (USSCS, 1975). The data for a small collection of soils, together with needed grain sizes, are furthermore provided below:

_Table 1: properties related to texture class_

Soil Type   (Saxton et al., 2005) |   | ksat | porosity | psi
-- | -- | -- | -- | --
| |   | mm/h | cm3/cm3 | cm
text class | 0 | 1 | 2 | 3
C | 1 | 2.5 | 0.5 | 50.0
CL | 2 | 4.2 | 0.5 | 50.0
L | 3 | 18.5 | 0.5 | 40.0
S | 4 | 112.0 | 0.5 | 20.0
SaCL | 5 | 7.0 | 0.4 | 35.0
SaL | 6 | 80.0 | 0.5 | 40.0
Si | 7 | 42.0 | 0.5 | 40.0
SiC | 8 | 13.0 | 0.6 | 40.0
SiCL | 9 | 25.0 | 0.5 | 40.0
SiL | 10 | 17.4 | 0.5 | 40.0
Water (W) | 20 | 0.0 | 0.0 | 0.0
Urban (A) | 21 | 0.0 | 0.2 | 40.0
Salt pans (m) | 22 | 0.0 | 0.4 | 40.0
Rock/outcrops | 23 | 0.0 | 0.1 | 40.0


