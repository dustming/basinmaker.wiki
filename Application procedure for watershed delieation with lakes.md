# Requried inputs dataset

An example of input dataset for a small watershed can be downloaded [here](https://github.com/dustming/RoutingTool/wiki/Files/Example_Watershed_Lake_delieation.zip). List of the files in the example folder are following, detailed describe of each dataset is in following sectioons.  

  File_Name         | Used for                    |  Describtion                        | Source         
:-------------------| :-------------------------- | :-----------------------------------| :-------------
merit_dem_big.tif   | Watershed delieation        | DEM raster dataset for a large domain | MERIT   
merit_dem_small.tif | Watershed delieation        | DEM raster dataset for a small watershed |MERIT    
HyLake.shp          | Watershed delieation        | Lake polygons | (Messager et al. 2016)  
obsfinal.shp        | Watershed delieation        | Observation points features | WSC and USGS    
narivs_new_b5.shp   | Routing parameter estimation| Buffered stream line with Bankfull width and depth informations| (Andreadis et al. 2013)    
landuse.tif         | Routing parameter estimation| Land used dataset| MCD12Q1   
Landuse.csv         | Routing parameter estimation| Table indicate flood plain roughness coefficient correspond each land use type in 'landuse.tif' | (Asante et al. 2007)    


To delineate watershed with lakes, following dataset are needed: 

- DEM:   A hydrologcial consistent DEM is prefered here. For example, global hydrologically consistent DEM dataset [HydroSHEDS](https://www.hydrosheds.org/) and [MERIT](http://hydro.iis.u-tokyo.ac.jp/~yamadai/MERIT_DEM/). DEM dataset prefered to be in ".tif" format and can be in any resulotion and spatial coordinate system. The extent of the DEM can be either larger than the extent of the target watershed or the same as the extent of the target watershed. 

- Lake polygons:   The lake polygon should be in ESRI shp format. Follow attributes needs to be inluced in the lake polygon shpfile: 1) ***Hylak_id***, the unique Id of each lake within the lake polygon shpfile; 2) ***Lake_type***, type of the lake should be interger; 3) ***Vol_total***, the volume of the lake in km<sup>3</sup>; 4) ***Depth_avg***, the average depth of the lake in m; 5) ***Lake_area***, the area of the lake in km<sup>2</sup>. The Lake polygons can be obtained from [HydroLAKE database]((https://www.hydrosheds.org/)) and all requred attribute are included. To use lake polygon from other source, required attributes need to be added into the attribute table.    

- Obervation point file: This is a pointfiles indecate the location of the streamflow observation guages. Following attribute needs to be included in this files: 1) ***STATION_NU***, the name of the observation guage; 2) ***Obs_ID***, the observation guage ID, which is a unique number assigned to each gauge; 3) ***DA_obs***, Observed drainage area in km<sup>2</sup>; and 4) ***SRC_obs***, the source of the observation guage, 'CA' for guage in Canada and 'US' for observation gauge in United States.

- Stream shpfile for Banfull width, depth and discharge, It is a line shpfile indicate river segments.The Banfull width, depth and discharge for each river segment is stored in the attribute of this line shpfile. 1)  ***WIDTH***, is the bankfull width in m; 2) ***DEPTH***, is the bankfull depth in m; 3) ***Q_Mean***, is the annual mean discharge in m<sup>3</sup>/s. Corespond to "narivs_new_b5.shp" in the example folder. 

-    




       




