Upscale from a finer grid to a coarser grid.
See also [wiki-downscale](https://github.com/metno/spider/wiki/How-to-downscale).

Example. Upscale a gridded field to a coarser grid (master grid) and save the field on out.nc.
Aggregate by cell averaging.

* `./spider.r 2010-01-01T06 --config_file test/ngcd_rr_upscale_sclaea1_scll01.cfg --ffin_template test/NGCD_RR_type2_yyyymmdd_test.nc --ffmaster test/master.nc --ffout out.nc --one_timestep_for_file`


Configuration file _test/ngcd_rr_upscale_sclaea1_scll01.cfg_ :

```
conf<-list(
           upscale=T,
           fun="mean",
           master_trim=T,
           master_mask=T,
           # input file
           ffin_varname="RR",
           ffin_hour_offset=-12,
           ffin_ndim=3,
           ffin_tpos=3,
           ffin_epos=NA,
           ffin_dimnames=c("X","Y","time"),
           ffin_proj4="+proj=laea +lat_0=52 +lon_0=10 +x_0=4321000 +y_0=3210000 +ellps=GRS80 +units=m +no_defs",
           # master grid
           ffmaster_varname="mask",
           ffmaster_ndim=2,
           ffmaster_tpos=NA,
           ffmaster_epos=NA,
           ffmaster_dimnames=c("lon","lat"),
           ffmaster_proj4="+proj=longlat +datum=WGS84",
           # out
           ffout_gridtype="lonlat",
           ffout_varname="rr",
           ffout_varlongname="total precipitation",
           ffout_varstandardname="precipitation_amount",
           ffout_varunit="mm",
           ffout_times_unit="D",
           ffout_proj4="+proj=longlat +a=6367470 +e=0 +no_defs",
           ffout_summary="daily precipitation (06 UTC previous day to 06 UTC day in timestamp) derived from NGCD RR",
           ffout_sourcestring="MET Norway post-processing of NGCD data",
           ffout_title="",
           ffout_diground=3
           )
```
***
