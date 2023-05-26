Many variables in openLISEM depend on the landuse for their spatial distribution. This data can be obtained from existing maps, field observations or remote sensing. One method to create input maps for these variables, is by setting a value for each land use type present in the catchment. For example for crop height, a value for forest, grasslands and arable land set. By combining these values with a land use map with these categories a map of the crop height in the catchment can be made.

To prepare the land use properties, a land use type unit map and a land use properties table are needed. Using the following code, a unit map can be used to read a table for an entire map:

> `propertymap = --matrixtable lookupscalar(property.tbl, column, unit.map)`  

with  
* `--matrixtable` - a global option that allows the use of 2-dimentional tables.
* `property.tbl` - 2D table of soil properties. Row represents land use type, Column represents variable.  
* `column` - The column which is read from the table (determines the read property).  
* `unit.map` - The soil type unit map.  

An example of a `property.tbl` is given below:

(note that the   file only    contains data, and not the text) | nr | Random    Roughness | Manning's    n | Plant   Height | Cover
-- | -- | -- | -- | -- | --
| - | - | cm | - | m | -
| - | 0 | 1 | 2 | 3 | 4
Densely Vegetated Farming | 1 | 1.0 | 0.03 | 1.0 | 0.8
Eroded Agricultural Land | 2 | 0.7 | 0.03 | 0.5 | 0.5
Flatland Intensive Farming | 3 | 1.0 | 0.03 | 1.0 | 0.8
Grasslands | 4 | 0.5 | 0.10 | 0.2 | 1.0
Grasslands and Open Wood | 5 | 0.5 | 0.10 | 0.2 | 1.0



