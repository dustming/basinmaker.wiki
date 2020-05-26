
**Table of Contents**

1. [Install required softwares (QGIS, GRASS and GDAL)](https://github.com/dustming/RoutingTool/wiki/Installation-of-the-toolbox#Install-required-softwares-(QGIS,-GRASS-and-GDAL)) 
2. [Install required addtional packages](https://github.com/dustming/RoutingTool/wiki/Installation-of-the-toolbox#Install-required-addtional-packages) 
3. [Install Lake river routing toolbox](https://github.com/dustming/RoutingTool/wiki/Installation-of-the-toolbox#Install-Lake-river-routing-toolbox) 
4. [Validate the installation](https://github.com/dustming/RoutingTool/wiki/Installation-of-the-toolbox#[Validate-the-installation) 



## Installation required softwares (QGIS, GRASS and GDAL)
- For windows system 

QGIS, GRASS and GDAL needs to be installed and can be dowloaded from [here](https://qgis.org/en/site/forusers/download.html). QGIS 3.x standalone installation is prefered. Normally QGIS 3.x intaller will automatecally intall both Gdal and GRASS 7.x within QGSI folders. Note GRASS and GDAL is not needed for several post processing tools. 

- For mac and linux system 

To do....


## Install required addtional packages

- Required python packages 

Following python packages are needed: os, sys, numpy, shutli, distutils, tempfile, copy, pandas, sqlite3. Those packaged need to be installed into the QGIS python. Methods to install python packages in QGIS python can be found [here](https://landscapearchaeology.org/2018/installing-python-packages-in-qgis-3-for-windows/). Option 2 in this link was tested. 

- Required GRASS addons 

Following GRASS addon is needed 'r.accumulate', 'r.clip', 'r.stream.basins', 'r.stream.order', 'r.stream.segment', 'r.stream.snap' and 'grass_session'. Procedures to install GRASS addon can be found [here](https://grasswiki.osgeo.org/wiki/AddOns). Note GRASS and GDAL is not needed for several post processing tools.  


## Install Lake river routing toolbox  

- Download the lake river routing toolbox 

Download source code of the lake river routing toolbox (Toolbox_QGIS) from [here](https://github.com/dustming/RoutingTool/tree/master/Toolbox_QGIS). Put the downloaded source code in any prefered folder for example 'C:/Document/Toolbox_QGIS/'. And then add 'C:/Document/Toolbox_QGIS/' into system variables: 'PYTHONPATH' and 'Path'. 

- Modify 'QGIS_Toolbox.bat' in the toolbox source code folder 

An example of the 'QGIS_Toolbox.bat' is shown here, you need modify the path of each variables based on your installation of QGIS. 

```
@echo off

SET OSGEO4W_ROOT=C:\QGIS310
SET GRASS_ROOT=C:\QGIS310\apps\grass\grass78
SET GISBASE=C:\QGIS310\apps\grass\grass78
SET QGISPrefixPath=C:\QGIS310\apps\qgis
SET GRASSBIN=C:\QGIS310\bin\grass78.bat
SET RoutingToolFolder=C:\Users\dustm\Documents\GitHub\RoutingTool\Toolbox_QGIS

@echo off
call %OSGEO4W_ROOT%\bin\o4w_env.bat
call %OSGEO4W_ROOT%\apps\grass\grass78\etc\env.bat
call qt5_env.bat
call py3_env.bat
@echo off

path %PATH%;%OSGEO4W_ROOT%\apps\qgis\bin
path %PATH%;%OSGEO4W_ROOT%\apps\qgis\python\plugins
path %PATH%;%OSGEO4W_ROOT%\apps\Qt5\bin
path %PATH%;%OSGEO4W_ROOT%\apps\Python37\Scripts

path %PATH%;%GRASS_ROOT%\lib
path %PATH%;%GRASS_ROOT%\bin
path %PATH%;%GRASS_ROOT%\script
path %PATH%;%RoutingToolFolder%


set GDAL_FILENAME_IS_UTF8=YES

SET PYTHONHOME=C:\QGIS310\apps\Python37

SET PYTHONPATH=%PYTHONPATH%;%OSGEO4W_ROOT%\apps\qgis\python;%OSGEO4W_ROOT%\apps\qgis\python\plugins;%OSGEO4W_ROOT%\apps\qgis\python\plugins\processing
SET PYTHONPATH=%PYTHONPATH%;%GRASS_ROOT%\etc\python\;%GRASS_ROOT%\etc\python\grass;%GRASS_ROOT%\etc\python\grass\script;%RoutingToolFolder%;%RoutingToolFolder%\Toolbox_Common_Functions

rem Set VSI cache to be used as buffer, see #6448
set VSI_CACHE=TRUE
set VSI_CACHE_SIZE=1000000

set QT_PLUGIN_PATH=%OSGEO4W_ROOT%\apps\qgis\qtplugins;%OSGEO4W_ROOT%\apps\qt5\plugins
set QGIS_PREFIX_PATH=%OSGEO4W_ROOT:\=/%/apps/qgis

cmd.exe    
```

## Validate the installation

First, open a command line window and type

```
QGIS_Toolbox.bat
```
If all system variables are successfully assgined, a new command line window will pop up. Then type

```
python
``` 
And then 

```
from ToolboxClass import LRRT
```
If everything goes on well, 'LRRT' will be successfully loaded.
