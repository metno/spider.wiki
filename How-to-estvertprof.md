(estvertprof) Estimation of (linear) vertical profiles

For each grid point, estimate the linear vertical profile based on the surrounding grid points.

The linear vertical profile for variable T in the surroundings of the generic i-th grid point is:

* T(z) = T0 + gamma * z

where z is the elevation (m): T0 is a constant (e.g. temperature at z=0 m a.m.s.l); gamma is the near-surface lapse rate (e.g. for temperature, units are degC/m).

We summarize the algorithm used to estimate the linear profile in the surroundings of the generic i-th grid point is (see [spider_estvertprof_step1.r](https://github.com/metno/spider/blob/master/lib/spider_estvertprof_step1.r)):

* Select all grid points that are within a square box of size (2*`evp_halfbox`) x (2*`evp_halfbox`) centered over the i-th grid point
* Get an idea of the spread of the actual vertical profile with respect to a plausible linear vertical profile
    * Given the vertical profile of the selected grid points, find the best value of T0 when gamma is set to `evp_gamma` (e.g. for temperature one may use -0.0065 degC/m, that is the adiabatic lapse rate)
    * Compute the standard deviation of the differences: actual_value_at_z - (T0 + `evp_gamma` * z) for several elevation bands
* The standard deviations we found in the step above will be used to constrain the optimization of gamma in the next step. The idea is that we want to give more weight to those point that are in elevation bands where the actual vertical profile is linear.
* Optimize simultaneously the values of T0 and gamma. The initial conditions are T0=T0_obtained_above and gamma=`evp_gamma`. Then we perform a constrained min-least-squared optimization, where the min and max allowed values are: for T0 (`evp_t0_min`,`evp_t0_max`); for gamma (`evp_gamma_min`,`evp_gamma_max`). Details on the optimization function can be found in function [opt_vertprof_basic_2pars()](https://github.com/metno/spider/blob/master/lib/optimize_vertprof.r). 

In order to speed up the procedure, the linear profiles are not computed over the original grid. Instead, they are computed on a "coarse" grid that is obtained by aggregating the cells of the original grid into larger boxes. What does this means? It means that in the algorithm above, the i-th grid point is on the coarse grid. The aggregation factor is specified in the config file as `evp_agg_fact` (unit is number grid cells). Then, the results obtained on the coarse grid are downscaled onto the original grid by means of a distance-weighted averaging procedure (see [spider_estvertprof_step2.r](https://github.com/metno/spider/blob/master/lib/spider_estvertprof_step2.r)), where the scaling factor used to determine the weights is `evp_weight_dh_scale` (same units as the grid dimensions, e.g. metres for UTM coordinate reference system).

Command line example:

   `./spider $yyyy-$mm-$dd\T06 --date2 $yyyy-$mm-$dd\T06 --config_file config.ini --ffin_template $iff --ffout $off --one_timestep_for_file`

NOTE: in the current version, estvertprof works only for one timestep. If one needs to estimate the vertical profile for more than one timestep, then spider should be called several times, each time with a different date.


Example of config.ini:

```
conf<-list(
           estvertprof=T,
#           cores=0,
           cores=NA,
           evp_halfbox=50000,
           evp_pmax=11000,
           evp_gamma=-0.0065,
           evp_t0_min=-60,
           evp_t0_max=40,
           evp_gamma_min=-0.02,
           evp_gamma_max=-0.001,
           evp_agg_fact=20,
           evp_weight_dh_scale=25000,
           #
           date.format="%Y-%m-%dT%H",
           time_step=1,
           time_unit="days",
           time_bnds_string="days",
           year_string="%Y",
           month_string="%m",
           day_string="%d",
           hour_string="%H",
           min_string="%M",
           #
           # input file
           ffin_varname="tg",
           ffin_ndim=3,
           ffin_tpos=3,
           ffin_epos=NA,
           ffin_dimnames=c("X","Y","time"),
           ffin_proj4="+proj=utm +zone=33 +datum=WGS84 +units=m +no_defs +ellps=WGS84 +towgs84=0,0,0",
           ffindem="/home/cristianl/data/geoinfo/seNorge2_dem_UTM33.nc",
           ffindem_varname="elevation",
           ffindem_ndim=2,
           ffindem_tpos=NA,
           ffindem_epos=NA,
           ffindem_dimnames=c("easting","northing"),
           ffindem_proj4="+proj=utm +zone=33 +datum=WGS84 +units=m +no_defs +ellps=WGS84 +towgs84=0,0,0",
           # master grid
           ffout_gridtype="utm33",
           ffout_varname="tg",
           ffout_varlongname="near-sruface daily mean temperature",
           ffout_varstandardname="air_temperature",
           ffout_varunit="Celsius",
           ffout_times_unit="H",
           ffout_proj4="+proj=utm +zone=33 +datum=WGS84 +units=m +no_defs +ellps=WGS84 +towgs84=0,0,0",
           ffout_summary="daily mean temperature (06 UTC previous day to 06 UTC day in timestamp) derived from seNorge_2018 TG",
           ffout_sourcestring="MET Norway post-processing of seNorge_2018 data",
           ffout_title="seNorge_2018_NorthernForest_release",
           ffout_diground=3
           )
```