List of available options

| name | description |
|------|-------------|
| list_values | list values in a text file |
| standard | summary statics such as mean, standard deviation, percentiles ... |
| freqdist | frequency distribution given thresholds and conditions |
| wave_nrgx | energy distribution based on spatial scale decomposition through wavelets |
| ellipsis | thresholding, object recognition, ellipsis matching |


Summary statistics (--summ_stat_fun standard)
---------------------------------------------


wavelet (--summ_stat_fun wave_nrgx)
-----------------------------------

`./spider.r 2010-01-01T06 --date2 2010-01-01T06 --config_file test/ngcd_rr_stat_summ_wave_nrgx.cfg --ffin_template test/NGCD_RR_type2_yyyymmdd_test.nc --ffmaster test/master.nc --ffout_summ_stat out_wave_nrgx.txt`

Frequency distribution (--summ_stat_fun freqdist)
-------------------------------------------------

* summ_stat_r. Thresholds specified as a list e.g. "1,2,3". A long sequence can be specified also as e.g. 1,2,...,10 (first, second,..., then the last element). Negative numbers must be specified with "_" instead of "-" (e.g. "_10" stands for -10).
* summ_stat_b. Condition type. One of 'below' (< x), 'below=' (<= x), '=within' (<= x <), 'within' (< x <), 'within=' (< x <=), '=within=' (<= x <=), 'above' (> x), or 'above=' (>= x). For threshold plots 'below/above' computes frequency below/above the threshold, and 'within' computes the frequency between consecutive thresholds

Output is a text file, one row for each time step with the date-time and the list with the number of gridpoints fulfilling the conditions specified through the thresholds. Then, the last column report the total number of non-NA gridpoints.

Command line example: