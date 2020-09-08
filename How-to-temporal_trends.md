Estimate temporal trends extracted from gridded datasets and assess the field significance of the trend.

Trends are computed separately for each grid point. The method implemented is the Theil-Sen (median-slope) regression as described by Wilks (2019) p. 283.

Are the trends significant with respect to the hypothesis of no trend in the data? We face the problem of multiplicity for independent tests (Wilks, 2019).
Answer to this question is obtained by applying Mann-Kendall trend test (Wilks, 2019, p. 178) to the timeseries at each grid point.
Then, the problem of multiplicity for independent tests is solved as described by Wilks (2019) p. 195. A Benjamini-Hochberg meta-test is performed with a predefined global test level (or critical false discovery rate). 

| command line | description |
|--------------|-------------|
| --temporal_trend | enable the calculation of the temporal trend |
| --temporal_trend_elab | elaboration type: "Theil_Sen_regression", "Mann_Kendall_trend_test" |
| --temporal_trend_FDR | false discovery rate for the Benjamini‐Hochberg meta test of the p-values used to assess field significance (default 0.05) | 



Reference:
* Wilks, D.S., 2019. Statistical methods in the atmospheric sciences. 4th Edition.