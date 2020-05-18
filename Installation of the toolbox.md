
**Table of Contents**

1. [Install required softwares (QGIS, GRASS and GDAL)](https://github.com/dustming/RoutingTool/wiki/Installation-of-the-toolbox#Install-required-softwares-(QGIS,-GRASS-and-GDAL)) 
2. [Install required addtional packages](https://github.com/dustming/RoutingTool/wiki/Installation-of-the-toolbox#Install-required-addtional-packages) 
2. [Install Lake river routing toolbox](https://github.com/dustming/RoutingTool/wiki/Installation-of-the-toolbox#Install-Lake-river-routing-toolbox ) 


## Installation required softwares (QGIS, GRASS and GDAL)
- For windows system 
QGIS, GRASS and GDAL needs to be installed and can be dowloaded from [here](https://qgis.org/en/site/forusers/download.html). QGIS 3.x standalone installation is prefered. Normally QGIS 3.x intaller will automatecally intall both Gdal and GRASS 7.x within QGSI folders. Note GRASS and GDAL is not needed for several post processing tools. 
### For mac and linux system 
To do....


## Install required addtional packages

- Required python packages 

Following python packages are needed: os, sys, numpy, shutli, distutils, tempfile, copy, pandas, sqlite3. Those packaged need to be installed into the QGIS python. Methods to install python packages in QGIS python can be found [here](https://landscapearchaeology.org/2018/installing-python-packages-in-qgis-3-for-windows/). Option 2 in this link was tested. 

- Required GRASS addons 

Following GRASS addon is needed 'r.accumulate', 'r.clip', 'r.stream.basins', 'r.stream.order', 'r.stream.segment', 'r.stream.snap'. Procedures to install GRASS addon can be found [here](https://grasswiki.osgeo.org/wiki/AddOns). Note GRASS and GDAL is not needed for several post processing tools.  


## Install Lake river routing toolbox  

- Download the lake river routing toolbox 
Download source code of the lake river routing toolbox (Toolbox_QGIS) from [here] (https://github.com/dustming/RoutingTool/tree/master/Toolbox_QGIS). Put the downloaded source code in any prefered folder for example 'C:/Document/Toolbox_QGIS/'. And then add 'C:/Document/Toolbox_QGIS/' into system variables: 'PYTHONPATH' and 'Path'. 
