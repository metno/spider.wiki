specify a list of points in a given coordinate reference system (CRS).

List of proj4 for some CRSs:
* lon lat "+proj=longlat +datum=WGS84"
* ETRS_LAEA "+proj=laea +lat_0=52 +lon_0=10 +x_0=4321000 +y_0=3210000 +ellps=GRS80 +units=m +no_defs"
* utm33 "+proj=utm +zone=33 +datum=WGS84 +units=m +no_defs +ellps=WGS84 +towgs84=0,0,0"
* lcc (MEPS) "+proj=lcc +lat_0=63 +lon_0=15 +lat_1=63 +lat_2=63 +no_defs +R=6.371e+06"


Command line arguments:
* point_mask. Flag, extract a list of points from the field
* point_mask_x. easting-coordinates
* point_mask_y. northing-coordinates
* point_mask_labels. labels
* point_mask_proj4. proj4 for point CRS

Example of usage. 
Suppose you have fields of a variable VAR in a list of net-cdf files, they share a similar file name except for the date that is changing.
The filename is something like myPath/myFile_yyyymmdd.nc (yyyy=year, mm=month, dd=day).
Note that if some regions the strings yyyy mm dd are not working (eg dd is included in the path), then you can specify different strings: --year_string , --month_string , --day_string .
One file for each day.
The CRS of the fields is lon-lat.

The objective of our program is to extract three points (we know the utm33 x- and y- coordinates: (x1,y1) (x2,y2) (x3,y3) and we assign labels (lab1, lab2, lab3) ) from the fields in the time period 2010-01-01 to 2010-01-20.
Then, the output is written on an output text file out.txt.

The command is:

`
$>spider.r 2010-01-01T06 --date2 2010-01-20T06 --ffin_template myPath/myFile_yyyymmdd.nc --config_file example.ini --ffout_summ_stat out.txt 
`

NOTE: use the command line argument `--ffout_summ_stat_append` to append the output on an existing file.

The example.ini should be something like this:

```
conf<-list(
           spider_path="/home/cristianl/projects/spider",
           summ_stat=T,
           point_mask=T,
           point_mask_x=c( "x1" , "x2" , "x3" ),
           point_mask_y=c( "y1" , "y2" , "y3" ),
           point_mask_labels=c( "lab1" , "lab2" , "lab3" ),
           point_mask_proj4="+proj=utm +zone=33 +datum=WGS84 +units=m +no_defs +ellps=WGS84 +towgs84=0,0,0",
           point_mask_method="bilinear",
           time_step=1,
           time_unit="day",
           summ_stat_fun="list_values",
           # input file
           ffin_varname="VAR",
           ffin_ndim=3,
           ffin_tpos=3,
           ffin_epos=NA,
           ffin_dimnames=c("lon","lat","time"),
           ffin_proj4="+proj=longlat +datum=WGS84"
          )
```