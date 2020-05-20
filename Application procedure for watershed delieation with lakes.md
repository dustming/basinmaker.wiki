# Required inputs dataset

An example of input dataset for a small watershed can be downloaded [here](https://github.com/dustming/RoutingTool/wiki/Files/Example_Watershed_Lake_delieation.zip). List of the files in the example folder are following, detailed describe of each dataset is in following sections.  

  File_Name         | Used for                    |  Description                        | Source         
:-------------------| :-------------------------- | :-----------------------------------| :-------------
merit_dem_big.tif   | Watershed delineation        | DEM raster dataset for a large domain | MERIT   
merit_dem_small.tif | Watershed delineation        | DEM raster dataset for a small watershed |MERIT    
HyLake.shp          | Watershed delineation        | Lake polygons | (Messager et al. 2016)  
obsfinal.shp        | Watershed delineation        | Observation points features | WSC and USGS    
narivs_new_b5.shp   | Routing parameter estimation| Buffered stream line with Bankfull width and depth information| (Andreadis et al. 2013)    
landuse.tif         | Routing parameter estimation| Land used dataset| MCD12Q1   
Landuse.csv         | Routing parameter estimation| Table indicate flood plain roughness coefficient correspond each land use type in 'landuse.tif' | (Asante et al. 2007)    


To delineate watershed with lakes, following dataset are needed: 

- **DEM**:   A hydrologically consistent DEM is preferred here. For example, global hydrologically consistent DEM dataset [HydroSHEDS](https://www.hydrosheds.org/) and [MERIT](http://hydro.iis.u-tokyo.ac.jp/~yamadai/MERIT_DEM/). DEM dataset prefer to be in ".tif" format and can be in any resolution and spatial coordinate system. The extent of the DEM can be either larger than the extent of the target watershed or the same as the extent of the target watershed. 

- **Lake polygons**:   The lake polygon should be in ESRI shp format. Follow attributes needs to be include in the lake polygon shpfile: 1) ***Hylak_id***, the unique Id of each lake within the lake polygon shpfile; 2) ***Lake_type***, type of the lake should be integer; 3) ***Vol_total***, the volume of the lake in km<sup>3</sup>; 4) ***Depth_avg***, the average depth of the lake in m; 5) ***Lake_area***, the area of the lake in km<sup>2</sup>. The Lake polygons can be obtained from [HydroLAKE database]((https://www.hydrosheds.org/)) and all required attribute are included. To use lake polygon from other source, required attributes need to be added into the attribute table.    

- **Observation point file**: This is a point files indicate the location of the streamflow observation gauges. Following attribute needs to be included in this files: 1) ***STATION_NU***, the name of the observation guage; 2) ***Obs_ID***, the observation guage ID, which is a unique number assigned to each gauge; 3) ***DA_obs***, Observed drainage area in km<sup>2</sup>; and 4) ***SRC_obs***, the source of the observation gauges, 'CA' for gauges in Canada and 'US' for observation gauge in United States.

- **Stream shpfile for Bankfull width, depth and discharge**, It is a line shpfile indicate river segments. The Bankfull width, depth and discharge for each river segment is stored in the attribute of this line shpfile. 1)  ***WIDTH***, is the Bankfull width in m; 2) ***DEPTH***, is the Bankfull depth in m; 3) ***Q_Mean***, is the annual mean discharge in m<sup>3</sup>/s. Correspond to "narivs_new_b5.shp" in the example folder. 

- **Landuse raster**, a landuse raster which will be used to estimate the floodplain roughness coefficient. Preferred to be the same resolution and the same coordinate system as DEM. 

- **Roughness landuse table**, It is a table describe the floodplain roughness coefficient correspond to a given landuse type. The table should have two columns: ***RasterV*** and ***MannV***. ***RasterV*** is the landuse value in the landuse raster for each land use type and the ***MannV*** is the roughness coefficient value for each landuse type.   




       




