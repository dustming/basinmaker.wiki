**Function:**
   This ArcGIS toolbox generated the weight of NetCDF grids for each polygon(HRU/sub-basin).

**Required inputs:**
    Only require two files: NetCDF file and HRU/sub-basin polygon files. Two files should under the same coordinate system. The WGS 84 is prefered. 
    1. NetCDF forcing structure:
         dimensions:
            rlat = 12 ;
            rlon = 12 ;
            time = UNLIMITED ; // (43825 currently)
         variables:
            float lat(rlat, rlon) ;
            float lon(rlat, rlon) ;
            .... and other variables.
    2.HRU/sub-basin polygons in shp format require to includs following two colomns:
            SubId: it is the catchemnt Id/HRU ID   
            IsLake: set -1 for all polygons
**The Output:**

     
     