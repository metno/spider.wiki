SPIDER is an application to post-process gridded datasets.

Post-processing available:

* crop a region (--crop xmin xmax ymin ymax)
* upscale to a coarser grid
* downscale to a finer grid
* latte - interpolation vertical profile
* mask out grid points (either with a raster mask or a polygon-shapefile)
* MET Norway radar: data quality control
* data quality control
* MET Norway radar data: convert from equivalent_reflectivity_factor to rain rate (mm/h) 
* summary statistics
   * spatial scale decomposition (wave NRG)
   * standard (time;mean;stdev;min;q01;q05;q10;q20;q25;q50;q75;q80;q90;q95;q99;max;thr_gt;ncell;fcell)
   * frequency distribution "freqdist"(e.g., time;num_below_1;num_below_2;...;num_below_10)
* verification statistics
   * if gridded output is required (--ffout specified), then the verification score is computed independently for each gridpoint and it is aggregated over all the timesteps. The output file is a netcdf file.
   * if not gridded output is required, then the verification score is computed independently for each timestep and it considers simultaneously all the gridpoints. The output file is a text file with one row for each timestep.

Once the post-processing have been completed, then it is possible to:

* fill gaps
* Aggregate gridpoint-by-gridpoint over time

Finally, the gridded output is written (when this is required).

Command line options for I/O
----------------------------

* How to specify the time interval to consider
