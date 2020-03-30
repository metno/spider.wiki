A shapefile can be used to mask out grid points in a raster.

Command line arguments:
* polygon_mask. Flag, mask out with polygons is required
* ffin_polygon_shp. filename for the shapefile with polygons
* polygon_layer. name of the layer within the shapefile
* polygon_data_field. name of the data field to use
* polygon_ids. IDs of the polygons to use

Since a shapefile may include several polygons, the user must select those to use.
For this purpose, the user must specify the _layer_ , then the _data field_ within that chosen layer, then the _identifiers_ within that chosen data field.

Want to have a look inside the shapefile? Try
```
library(rgdal)
file<-"your_file.shp"
# view layers and much more
ogrInfo(file)
layer<-"your_layer"
poly<-readOGR(file,layer,stringsAsFactors=F,verbose=F)
# view fields
names(poly@data)
# values
poly@data$your_field
```

Example of usage (statistics on frequency distribution):

`
$>spider.r 2010-01-01T06 --date2 2010-01-20T06 --ffin_template xxxx --config_file example.ini --ffmaster yyyy --ffout_summ_stat out.txt --ffin_varname tx --ffmaster_varname tx --summ_stat_r 1 2 ... 60 --summ_stat_b above --polygon_mask --ffin_polygon_shp shapefile_name.shp --polygon_layer shapefile_layer --polygon_data_field ID --polygon_ids 1 2 3
`


The example.ini should be something like this:

```
conf<-list(
           spider_path="/home/cristianl/projects/spider",
           time_step=1,
           time_unit="day",
           summ_stat=T,
           summ_stat_fun="freqdist",
           master_mask=T,
           master_trim=T,
           # input file
           ffin_ndim=3,
           ffin_tpos=3,
           ffin_epos=NA,
           ffin_dimnames=c("lon","lat","time"),
           ffin_proj4="+proj=longlat +datum=WGS84",
           # master grid
           ffmaster_ndim=3,
           ffmaster_tpos=3,
           ffmaster_epos=NA,
           ffmaster_dimnames=c("lon","lat","time"),
           ffmaster_proj4="+proj=longlat +datum=WGS84"
          )
```