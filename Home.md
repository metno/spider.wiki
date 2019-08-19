SPIDER is an application to post-process gridded datasets.

Post-processing available:

* crop a region (--crop xmin xmax ymin ymax)
* upscale to a coarser grid
* downscale to a finer grid
* latte - interpolation vertical profile
* MET Norway radar: data quality control
* data quality control
* MET Norway radar data: convert from equivalent_reflectivity_factor to rain rate (mm/h) 
* summary statistics
   * spatial scale decomposition (wave NRG)
   * standard (time;mean;stdev;min;q01;q05;q10;q20;q25;q50;q75;q80;q90;q95;q99;max;thr_gt;ncell;fcell)

Once the post-processing have been completed, then it is possible to:

* fill gaps
* Aggregate gridpoint-by-gridpoint over time

Finally, the gridded output is written