
Downscale a gridded field from a coarser grid to a finer grid.
The two grids may have different coordinate reference system, that must be specified through their proj4 strings.

Example: downscale the ERA5 field for January the 1st, 1990 to a higher resolution grid by using bilinear interpolation.
The ERA5 field is on the file test/eahres_rr_scll0125_19900130.nc (template for the filename is _test/eahres_rr_scll0125_yyyymmdd.nc_).
The fine grid, or master grid, is stored in the file _test/master.nc_.
Output file is _out.nc_.

* ` ./spider.r 1990-01-30T06 --config_file test/eahres_rr_scll0125_scll01.cfg --ffin_template test/eahres_rr_scll0125_yyyymmdd.nc --ffmaster test/master.nc --ffout out.nc --one_timestep_for_file`


Config file is _spider/test/eahres_rr_scll0125_scll01.cfg_:

```
conf<-list(
           downscale=T,
           fun="bilinear",
           master_trim=T,
           master_mask=T,
           # input file
           ffin_varname="precipitation_amount_acc",
           ffin_ndim=3,
           ffin_tpos=3,
           ffin_epos=NA,
           ffin_dimnames=c("lon","lat","time"),
           ffin_proj4="+proj=longlat +datum=WGS84",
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
           ffout_varlongname="Accumulated total precipitation",
           ffout_varstandardname="precipitation_amount",
           ffout_varunit="mm",
           ffout_times_unit="D",
           ffout_proj4="+proj=longlat +a=6367470 +e=0 +no_defs",
           ffout_summary="daily precipitation (06 UTC previous day to 06 UTC day in timestamp) derived from ERA5 hourly precipitation amounts",
           ffout_sourcestring="MET Norway post-processing of Copernicus ERA5 data",
           ffout_title="",
           ffout_diground=6
           )
```