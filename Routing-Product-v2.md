### The Routing Products 

The routing product distributed under XXXX is providing several shape files:
1.  `catchment_without_merging_lakes.*` containing XXXX
2.  `drainage_region_outline_XXXX_YYYYY.*` containing drainage region outline of subregion YYYYY within region XXXX (more details [here](https://github.com/dustming/basinmaker/wiki/Routing-Product-v2#drainage-region-outline-drainage_region_outline_xxxx_yyyyy))
3.  `finalcat_info_riv.*` containing XXXX
4.  `finalcat_info.*` containing XXXX (more details [here](https://github.com/dustming/basinmaker/wiki/Routing-Product-v2#catchment-information-shapefile-finalcat_info))
5.  `obs_gauges.*` containing XXXX
6.  `river_without_merging_lakes.*` containing XXXX
7.  `sl_connected_lake.*` containing XXXX
8.  `sl_non_connected_lake.*` containing XXXX

### XXXXX `catchment_without_merging_lakes` 

The attributes are the same as in `final cat_info.*`. Please see [here](https://github.com/dustming/basinmaker/wiki/Routing-Product-v2#catchment-information-shapefile-finalcat_info).

### Drainage region outline `drainage_region_outline_XXXX_YYYYY`

| Name | Unit | Type | Description and Specific Values |
| :--- | :--- | :--- | :------------------------------ |
| Id        | | Integer | |
| region    | | Integer | |
| sub_reg   | | Integer | |

### XXXXX `finalcat_info_riv`

The attributes are the same as in `final cat_info.*`. Please see [here](https://github.com/dustming/basinmaker/wiki/Routing-Product-v2#catchment-information-shapefile-finalcat_info).

### Catchment Information Shapefile `finalcat_info` 
The following attributes can be found in `finalcat_info`:

| Name | Unit | Type | Description and Specific Values |
| :--- | :--- | :--- | :------------------------------ |
| SubId      | [-]     | Integer | (Sub)Basins ID |
| DowSubId   | [-]     | Integer | ID of basin upstream of current basin |
| RivSlope   | ???     | Float   | Slope of river |
| RivLength  | ???     | Float   | Length of river |
| BasSlope   | ???     | Float   | Slope of basin |
| BasAspect  | ???     | Float   | Aspect of basin |
| BasArea    | [m<sup>2</sup>]    | Float   | Area of basin |
| BkfWidth   | ???     | Float   | Bankfull width (width of river when full) |
| BkfDepth   | ???     | Float   | Bankfull depth (depth of river when full) |
| Lake_Cat   | [-]     | Integer | Lake category<br>0: basin without lake<br>1: basin with lake and lake connected by river network<br>2: basin with lake and lake not connected by the river network |
| HyLakeId   | [-]     | Integer | Basin ID in HydroLAKES database |
| LakeVol    | [km<sup>3</sup>]   | Float   | Volume of lake; 0.0 for basins w/o lake |
| LakeDepth  | [m]     | Float   | Depth of lake; 0.0 for basins w/o lake |
| LakeArea   | [m<sup>2</sup>]    | Float   | Area of lake; 0.0 for basins w/o lake |
| Laketype   | [-]     | Integer | Type of lake (assigned by HydroLAKES)<br>0: basin without lake<br>1: basin with lake and lake is natural<br>2: basin with lake and lake is reservoir<br>3: basin with lake and lake is natural with regulations |
| Has_Gauge  | [-]     | Integer | Basin has streamflow gauge station at outlet<br>0: basin has no observation streamflow gauge station<br>1: basin has streamflow gauge station |
| MeanElev   | ???     | Float   | Basin mean elevation |
| FloodP_n   | ???     | Float   | XXXX |
| Q_Mean     | [m<sup>3</sup>/s]  | Float   | Basin mean streamflow; estimated based on XXXX |
| Ch_n       | ???     | Float   | XXXX |
| DrainArea  | [m<sup>2</sup>]    | Float   | Basin drainage area based on routing product |
| Strahler   | [-]     | Integer | XXXX |
| Seg_ID     | [-]     | Integer | XXXX |
| Seg_order  | [-]     | Integer | XXXX |
| Max_DEM    | ???     | Float   | XXXX |
| Min_DEM    | ???     | Float   | XXXX |
| DA_Obs     | [-]     | Float   | Basin drainage area reported by institution providing streamflow gauge observations; 0.0 for basins w/o streamflow gauge station |
| DA_error   | [%]     | Float   | Error between basin drainage area reported by institution providing streamflow gauge observations (`DA_Obs`) and drainage area based on routing product (`DrainArea`) |
| Obs_NM     | [-]     | String  | Name of streamflow observation gauging station (`Null` for basins w/o streamflow gauging station) |
| SRC_obs    | [-]     | String  | Country operating streamflow gauging station (CA=WSC and US=USGS; `Null` for basins w/o streamflow gauging station) |
| centroid_x | [deg_W] | Float   | Basin centroid longitude |
| centroid_y | [deg_N] | Float   | Basin centroid latitude |

### XXXXX `obs_gauges`

| Name | Unit | Type | Description and Specific Values |
| :--- | :--- | :--- | :------------------------------ |
| cat          | | Integer | | 
| label        | | String  | | 
| STATION_NU   | | String  | why is that not `Obs_NM`? | 
| Obs_ID       | | Integer | | 
| DA_obs       | | Float   | | 
| SRC_obs      | | String  | | 
| Obs_IDn      | | Integer | what's the differemce to `Obs_ID`??? |   
| layer        | | String  | needed? |
| path         | | String  | needed? |

### XXXXX `river_without_merging_lakes`

The attributes are the same as in `final cat_info.*`. Please see [here](https://github.com/dustming/basinmaker/wiki/Routing-Product-v2#catchment-information-shapefile-finalcat_info).

### XXXXX `sl_connected_lake`

This information is coming directly from the HydroLAKES database. The attribute names in the shapefile are the ones used in HydroLAKES. In total, five attributes will be used for the Routing Product. The attribute names used therein are indicated in the following table. The other attributes and their values are only kept for completeness and user's convenience.

| Name<br>HydroLAKES | Name<br>Routing Product | Unit | Type | Description and Specific Values |
| :--- | :--- | :--- | :--- | :------------------------------ |
| Hylak_id     | HyLakeId  | | Integer | | 
| Lake_name    | n/a 	   | | String  | | 
| Country      | n/a 	   | | String  | | 
| Continent    | n/a 	   | | String  | | 
| Poly_src     | n/a 	   | | String  | | 
| Lake_type    | Laketype  | | Integer | | 
| Grand_id     | n/a       | | Integer | | 
| Lake_area    | LakeArea  | | Float   | | 
| Shore_len    | n/a       | | Float   | | 
| Shore_dev    | n/a       | | Float   | | 
| Vol_total    | LakeVol   | | Float   | | 
| Vol_res      | n/a       | | Float   | | 
| Vol_src      | n/a       | | Integer | | 
| Depth_avg    | LakeDepth | | Float   | | 
| Dis_avg      | n/a	   | | Float   | | 
| Res_time     | n/a	   | | Float   | | 
| Elevation    | n/a	   | | Integer | | 
| Slope_100    | n/a	   | | Float   | | 
| Wshd_area    | n/a	   | | Float   | | 
| Pour_long    | n/a	   | | Float   | | 
| Pour_lat     | n/a	   | | Float   | | 
| layer	       | n/a	   | | String  | remove | 
| path	       | n/a	   | | String  | remove | 

### XXXXX `sl_non_connected_lake`

This information is coming directly from the HydroLAKES database. The attribute names in the shapefile are the ones used in HydroLAKES. In total, five attributes will be used for the Routing Product. The attributes are the same as in `sl_connected_lake.*`. Please see [here](https://github.com/dustming/basinmaker/wiki/Routing-Product-v2#xxxxx-sl_connected_lake) for the list of attributes. The attribute names used therein are indicated in the table. The other attributes and their values are only kept for completeness and user's convenience.

### Known issues with the Routing Product:
* XXXX
* XXXX

Users are encouraged to report inconsistencies with the product. Please either report either to Ming Han (ming.han@uwaterloo.ca) or create an Issue.