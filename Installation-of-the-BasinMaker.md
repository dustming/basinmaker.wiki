# Table of content 
1. [Overview](https://github.com/dustming/RoutingTool/wiki/Installation-of-the-BasinMaker#overview)
2. [Install QGIS and GRASS in different systems](https://github.com/dustming/RoutingTool/wiki/Installation-of-the-BasinMaker#Install-QGIS-and-GRASS-in-different-systems)
   
     1.1 [Install QGIS and GRASS in Windows systems]()
   
     1.2 [Install QGIS and GRASS in Ubuntu systems]()
   
     1.3 [Install QGIS and GRASS in Graham systems]()

3. [Install other dependent python packages](https://github.com/dustming/RoutingTool/wiki/Installation-of-the-toolbox#Install-in-Ubuntu-system) 
4. [Install BasinMaker](https://github.com/dustming/RoutingTool/wiki/Installation-of-the-BasinMaker#Install-BasinMaker) 

# Overview
The BasinMaker is developed using Python3 languages and the installation of the BasinMaker itself is very simple, the hard part is to install QGIS and GRASS GIS under the same python environment since the BasinMaker using some functions from both QGIS and GRASS GIS. A list of dependent python packages can be found in the following Table 1. And List of GRASS addons needed by the toolbox is showed in Table 2. 

The installation of BasinMaker can be divided into two steps. First, install the required packages and addons listed in Table 1 and Table 2. The installation procedure for the different operating systems can be found [here](https://github.com/dustming/RoutingTool/wiki/Installation-of-the-BasinMaker#Install-QGIS-and-GRASS-in-different-systems). Please note python3.8, QGIS 3.1x, and GRASS 7.x are preferred. The second step is to install BasinMaker itself, which can be found in [here]()

   
Table 1 List of python packages required by BasinMaker
| Python   packages               	| Come from 	| How to install  	|
|---------------------------------	|-----------	|-----------------	|
| qgis                            	| QGIS      	| [Section 2](https://github.com/dustming/RoutingTool/wiki/Installation-of-the-BasinMaker#Install-QGIS-and-GRASS-in-different-systems)       	|
| qgis.core                       	| QGIS      	|  [Section 2](https://github.com/dustming/RoutingTool/wiki/Installation-of-the-BasinMaker#Install-QGIS-and-GRASS-in-different-systems)       	|
| qgis.analysis                   	| QGIS      	|  [Section 2](https://github.com/dustming/RoutingTool/wiki/Installation-of-the-BasinMaker#Install-QGIS-and-GRASS-in-different-systems)       	|
| qgis.PyQt.QtCore                	| QGIS      	|  [Section 2](https://github.com/dustming/RoutingTool/wiki/Installation-of-the-BasinMaker#Install-QGIS-and-GRASS-in-different-systems)       	|
| simpledbf                       	| Python    	| pip             	|
| os                              	| Python    	| pip             	|
| sys                             	| Python    	| pip             	|
| numpy                           	| Python    	| pip             	|
| shutil                          	| Python    	| pip             	|
| distutils                       	| Python    	| pip             	|
| tempfile                        	| Python    	| pip             	|
| copy                            	| Python    	| pip             	|
| pandas                          	| Python    	| pip             	|
| sqlite3                         	| Python    	| pip             	|
| timeit                          	| Python    	| pip             	|
| grass_session                   	| Python    	| pip             	|
| grass.script                    	| GRASS     	|  [Section 2](https://github.com/dustming/RoutingTool/wiki/Installation-of-the-BasinMaker#Install-QGIS-and-GRASS-in-different-systems)       	|
| grass.pygrass.modules.shortcuts 	| GRASS     	|  [Section 2](https://github.com/dustming/RoutingTool/wiki/Installation-of-the-BasinMaker#Install-QGIS-and-GRASS-in-different-systems)       	|
| grass.pygrass.modules           	| GRASS     	|  [Section 2](https://github.com/dustming/RoutingTool/wiki/Installation-of-the-BasinMaker#Install-QGIS-and-GRASS-in-different-systems)       	|
| processing.core.Processing      	| GRASS     	|  [Section 2](https://github.com/dustming/RoutingTool/wiki/Installation-of-the-BasinMaker#Install-QGIS-and-GRASS-in-different-systems)       	|
| processing.tools                	| GRASS     	|  [Section 2](https://github.com/dustming/RoutingTool/wiki/Installation-of-the-BasinMaker#Install-QGIS-and-GRASS-in-different-systems)       	|

Table 2 list of Grass addons required by BasinMaker
| GRASS   ADDONS  	| How to install  	|
|-----------------	|-----------------	|
| r.accumulate    	| [Section 2](https://github.com/dustming/RoutingTool/wiki/Installation-of-the-BasinMaker#Install-QGIS-and-GRASS-in-different-systems)        	|
| r.clip          	| [Section 2](https://github.com/dustming/RoutingTool/wiki/Installation-of-the-BasinMaker#Install-QGIS-and-GRASS-in-different-systems)        	|
| r.stream.basins 	| [Section 2](https://github.com/dustming/RoutingTool/wiki/Installation-of-the-BasinMaker#Install-QGIS-and-GRASS-in-different-systems)        	|
| r.stream.snap   	| [Section 2](https://github.com/dustming/RoutingTool/wiki/Installation-of-the-BasinMaker#Install-QGIS-and-GRASS-in-different-systems)        	|
   
# Install QGIS and GRASS in different systems 

## Install QGIS and GRASS in Windows system
### Installation of software 
For the Windows system, QGIS and GRASS can be installed at the same by installing the QGIS with GRASS addon. The installer can be downloaded from [here](https://qgis.org/en/site/forusers/download.html). Normally we will have both QGIS and GRASS installed in the system, and both of them are linked with python3 under the QGIS installation folder. The installation of GRASS addon for Windows system can be found [here](https://grasswiki.osgeo.org/wiki/AddOns)

### Setup python environment for QGIS and GRASS GIS in Windows 

The python environment for QGIS and GRASS GIS in Windows can be set up by modifying the following command or copy them into a .bat file 
```
@echo off

SET OSGEO4W_ROOT=C:\QGIS310
SET GRASS_ROOT=C:\QGIS310\apps\grass\grass78
SET GISBASE=C:\QGIS310\apps\grass\grass78
SET QGISPrefixPath=C:\QGIS310\apps\qgis
SET GRASSBIN=C:\QGIS310\bin\grass78.bat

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

set GDAL_FILENAME_IS_UTF8=YES

SET PYTHONHOME=C:\QGIS310\apps\Python37

SET PYTHONPATH=%PYTHONPATH%;%OSGEO4W_ROOT%\apps\qgis\python;%OSGEO4W_ROOT%\apps\qgis\python\plugins;%OSGEO4W_ROOT%\apps\qgis\python\plugins\processing
SET PYTHONPATH=%PYTHONPATH%;%GRASS_ROOT%\etc\python\;%GRASS_ROOT%\etc\python\grass;%GRASS_ROOT%\etc\python\grass\script

rem Set VSI cache to be used as buffer, see #6448
set VSI_CACHE=TRUE
set VSI_CACHE_SIZE=1000000

set QT_PLUGIN_PATH=%OSGEO4W_ROOT%\apps\qgis\qtplugins;%OSGEO4W_ROOT%\apps\qt5\plugins
set QGIS_PREFIX_PATH=%OSGEO4W_ROOT:\=/%/apps/qgis
```

### Validate the installation

First, open a command-line window and type, and copy the modified above command or run a .bat file that contains the above-modified commands. 
Check if the current default python is the python from the QGIS folder.

```
>where python 
>C:\QGIS310\apps\Python37\python.exe
``` 
Check if we can load the required QGIS and GRASS packages 

```
>python
>>>from qgis.core import *
>>>import qgis
>>>from qgis.analysis import QgsNativeAlgorithms
>>>from qgis.PyQt.QtCore import *
>>>from qgis import processing
>>>from processing.core.Processing import Processing
>>>from processing.tools import dataobjects
>>>import grass.script as grass
>>>from grass.script import array as garray
>>>from grass.script import core as gcore
>>>import grass.script.setup as gsetup
>>>from grass.pygrass.modules.shortcuts import general as g
>>>from grass.pygrass.modules.shortcuts import raster as r
>>>from grass.pygrass.modules import Module

```

## Install QGIS and GRASS in Ubuntu systems
### Installation of software 
Similar to Windows, Both QGIS and GRASS can be installed at the same time by installing the QGIS with GRASS addon. The installation procedure is the following: 

- Check system default python 3 path and it's version, better be python3.8. 
```
which python3 
/user/bin/python3
python 
[GCC 9.3.0] on linux
Type "help", "copyright", "credits" or "license" for more information.
```
- Install QGIS with grass plugin 
Please following the instruction from [here](https://qgis.org/en/site/forusers/alldownloads.html#debian-ubuntu) to install QGIS with the GRASS plugin. 

```
sudo apt install gnupg software-properties-common

wget -qO - https://qgis.org/downloads/qgis-2020.gpg.key | sudo gpg --no-default-keyring --keyring gnupg-ring:/etc/apt/trusted.gpg.d/qgis-archive.gpg --import

sudo chmod a+r /etc/apt/trusted.gpg.d/qgis-archive.gpg

sudo add-apt-repository "deb https://qgis.org/debian `lsb_release -c -s` main"

sudo apt update

sudo apt install qgis qgis-plugin-grass

```

### Setup python environment for QGIS and GRASS GIS in Windows 

In an ubuntu system, the QGIS will be installed with system default python3. we can directly import QGIS using system default python3. 

```
python3 
>>>import qgis
>>>qgis.__file__  ### print qgis module path 
'/usr/lib/python3/dist-packages/qgis/__init__.py'
```
However, GRASS is not installed in the default as python3 site-packages. Need to setup a GRASS python environment by following steps.  

a) install GRASS GUI and GRASS development package 

```
sudo apt install grass-gui ### install grass GUI 
sudo apt install grass-dev ### install grass development package  
```

b) load GRASS GUI and find path grass python modules

```
grass ## to load the grass 
### open the interactive python shell within grass GUI.
>>>  import os 
>>>  os.environ['PYTHONPATH']
/usr/lib/grass78/etc/python
>>>  os.environ['GISBASE']
'/usr/lib/grass78'
```
We need to add printed PYTHONPATH and GISBASE into the system and python environment variables as following: 

```
export GISBASE='/usr/lib/grass78'
export QGISPrefixPath='/usr'

export PYTHONPATH=$PYTHONPATH:'/usr/lib/grass78/etc/python'  ### folder has a grass folder
export PYTHONPATH=$PYTHONPATH:'/usr/share/qgis/python/plugins' ## folder has db_manager and processing
export PYTHONPATH=$PYTHONPATH:'/usr/share/qgis/python' ## folder has plugin and console 
```
### Validate the installation
First, open a command line and then copy the modified above command line and then run the following commands. 
```
>python
>>>from qgis.core import *
>>>import qgis
>>>from qgis.analysis import QgsNativeAlgorithms
>>>from qgis.PyQt.QtCore import *
>>>from qgis import processing
>>>from processing.core.Processing import Processing
>>>from processing.tools import dataobjects
>>>import grass.script as grass
>>>from grass.script import array as garray
>>>from grass.script import core as gcore
>>>import grass.script.setup as gsetup
>>>from grass.pygrass.modules.shortcuts import general as g
>>>from grass.pygrass.modules.shortcuts import raster as r
>>>from grass.pygrass.modules import Module
```

# Install BasinMaker