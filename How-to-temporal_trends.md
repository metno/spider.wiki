Estimate temporal trends extracted from gridded datasets and assess the statistical significance of the trends.

Trends are computed separately for each grid point. The method implemented is the Theil-Sen (median-slope) regression as described by Wilks (2019) p. 283.

Are the trends significant with respect to the hypothesis of no trend in the data? We face the problem of multiplicity for independent tests (Wilks, 2019).
Answer to this question is obtained by applying Mann-Kendall trend test (Wilks, 2019, p. 178) to the timeseries at each grid point.
Then, the problem of multiplicity for independent tests is solved as described by Wilks (2019) p. 195. A Benjamini-Hochberg meta-test is performed with a predefined global test level (or critical false discovery rate). 

| command line | description |
|--------------|-------------|
| --temporal_trend | enable the calculation of the temporal trend |
| --temporal_trend_elab | elaboration type: "Theil_Sen_regression", "Mann_Kendall_trend_test" |
| --temporal_trend_FDR | false discovery rate for the Benjamini‐Hochberg meta-test of the p-values (default is 0.05) | 

NOTE: netCDF output file has prescribed variables:

    * Theil_Sen_regression. 
       * argv$ffout_varname         <- c( "a", "b", "n")
       * argv$ffout_varlongname     <- c( "estimate of the intercept of the temporal trend using Theil-Sen regression", "estimate of the slope of the temporal trend using Theil-Sen regression", "number of points used in the elaboration")
       * argv$ffout_varstandardname <- c( "intercept", "slope", "counter")
       * argv$ffout_varversion      <- c( "1.0", "1.0", "1.0")
       * argv$ffout_diground        <- 4
    * Mann_Kendall_trend_test
       * argv$ffout_varname         <- c( "z", "p_value", "n", "trend")
       * argv$ffout_varlongname     <- c( "standard Gaussian value Mann-Kendall trend test", "p-value Mann-Kendall trend test adjusted using Benjamini‐Hochberg method", "number of points used in the elaboration", paste0("trend significance with FDR=", round( argv$temporal_trend_FDR,3)))
       * argv$ffout_varstandardname <- c( "standard_Gaussian_value", "p_value", "counter","hypothesis_testing")
       * argv$ffout_varversion      <- c( "1.0", "1.0", "1.0", "1.0")
       * argv$ffout_diground        <- 6



Reference:
* Wilks, D.S., 2019. Statistical methods in the atmospheric sciences. 4th Edition.