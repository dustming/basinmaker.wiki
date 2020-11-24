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

## Install in Windows system
### Installation required softwares (QGIS, GRASS and GDAL)
QGIS, GRASS and GDAL needs to be installed and can be dowloaded from [here](https://qgis.org/en/site/forusers/download.html). QGIS 3.x standalone installation is prefered. Normally QGIS 3.x intaller will automatecally intall both Gdal and GRASS 7.x within QGSI folders. Note GRASS and GDAL is not needed for several post processing tools. 

### Install required addtional packages

- Required python packages 

Following python packages are needed: os, sys, numpy, shutli, distutils, tempfile, copy, pandas, scipy, simpledbf, sqlite3 and 'grass_session'. Those packaged need to be installed into the QGIS python. Methods to install python packages in QGIS python can be found [here](https://landscapearchaeology.org/2018/installing-python-packages-in-qgis-3-for-windows/). Option 2 in this link was tested. 

- Required GRASS addons 

Following GRASS addon is needed 'r.accumulate', 'r.clip', 'r.stream.basins', 'r.stream.order', 'r.stream.segment', 'r.stream.snap' and . Procedures to install GRASS addon can be found [here](https://grasswiki.osgeo.org/wiki/AddOns). Note GRASS and GDAL is not needed for several post processing tools.  


### Install Lake river routing toolbox  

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

### Validate the installation

First, open a command line window and type

```
QGIS_Toolbox.bat
```
If all system variables are successfully assigned, a new command line window will pop up. Then type

```
python
``` 
And then 

```
from ToolboxClass import LRRT
```
If everything goes on well, 'LRRT' will be successfully loaded.

## Install in Ubuntu system
### Installation required software (QGIS, GRASS, and GDAL)
- Check system default python 3 path
```
which python3 
/user/bin/python3
```
- Install qgis with grass plugin 
Please following the instruction from [here](https://qgis.org/en/site/forusers/alldownloads.html#debian-ubuntu) to install QGIS with GRASS plugin. 
```
sudo apt install gnupg software-properties-common

wget -qO - https://qgis.org/downloads/qgis-2020.gpg.key | sudo gpg --no-default-keyring --keyring gnupg-ring:/etc/apt/trusted.gpg.d/qgis-archive.gpg --import

sudo chmod a+r /etc/apt/trusted.gpg.d/qgis-archive.gpg

sudo add-apt-repository "deb https://qgis.org/debian `lsb_release -c -s` main"

sudo apt update

sudo apt install qgis qgis-plugin-grass

```
- Check QGIS and Grass python environment

In an ubuntu system, the QGIS will be installed with system default python3. we can directly import QGIS using system default python3. 

```
python3 
>>>import qgis
>>>qgis.__file__  ### print qgis module path 
'/usr/lib/python3/dist-packages/qgis/__init__.py'
```
However, GRASS is not installed in the default as python3 site-packages. Need to setup GRASS python environment by following steps.  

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

We need to add printed PYTHONPATH and GISBASE into the system environment variable every time we use the toolbox. 

```

export GISBASE='/usr/lib/grass78'
export PYTHONPATH=$PYTHONPATH:'/usr/lib/grass78/etc/python'
python3
>>> import grass.script as grass 
```
Now we know the key variables needed to set up the QGIS and GRASS python environment.

## Install the needed library
This part is the same as the procedure in the windows system. 

## Install toolbox 
Download the toolbox, and define the following system variables before using toolbox

```
export RoutingToolFolder='/home/dustming/Documents/RoutingTool-master/Toolbox_QGIS'
export GISBASE='/usr/lib/grass78'
export QGISPrefixPath='/usr'

export PYTHONPATH=$PYTHONPATH:'/usr/lib/grass78/etc/python'### folder has a grass folder
export PYTHONPATH=$PYTHONPATH:$RoutingToolFolder
export PYTHONPATH=$PYTHONPATH:'/usr/share/qgis/python/plugins' ## folder has db_manager and processing
export PYTHONPATH=$PYTHONPATH:'/usr/share/qgis/python' ## folder has plugin and console 
export PYTHONPATH=$PYTHONPATH:$RoutingToolFolder/Toolbox_Common_Functions
export PATH=$PATH:$RoutingToolFolder
export PATH=$PATH:$RoutingToolFolder/Toolbox_Common_Functions
```
### test run 
Go to tests folder and then 
```
python3 -m pytest test_RoutingNetworkTopologyUpdateToolset_riv
```
# Install BasinMaker