List of scores
--------------

Very much inspired by [verif](https://github.com/WFRT/verif)

Deterministic:

| score | description |
|-------|-------------|
| corr | Pearson's correlation (or Kendall or Spearman) |
| msess | mean squared error skill-score |
| seeps | stable equitable error in probability space |
| mbias | multiplicative bias |
| bias | bias |
| mae | mean absolute error |
| rmse | root mean squared error |
| rmsf | root mean squared factor |

Threshold:

| score | description |
|-------|-------------|
| a | hit |
| b | false allarm |
| c | miss |
| d | correct rejection |

Specify thresholds
------------------
Used only for non-gridded output

* --verif_r. Thresholds specified as a list e.g. "1,2,3". A long sequence can be specified also as e.g. 1,2,...,10 (first, second,..., then the last element). Negative numbers must be specified with "_" instead of "-" (e.g. "_10" stands for -10).
* --verif_b. Condition type. One of 'below' (< x), 'below=' (<= x), '=within' (<= x <), 'within' (< x <), 'within=' (< x <=), '=within=' (<= x <=), 'above' (> x), or 'above=' (>= x). For threshold plots 'below/above' computes frequency below/above the threshold, and 'within' computes the frequency between consecutive thresholds

Notes on scores
---------------

* msess. As in the paper by Isotta et al. (2019), MSESS can be applied in two ways: _spatial_ MSESS and _temporal_ MSESS.
  * spatial MSESS, the aggregation is done over the grid points. The final output is a time series.
  * temporal MSESS, the aggregation is done over the time. The final output is on a grid.
  * Spider can be used to compute both versions. If a gridded output file (--ffout) is specified, then "temporal MSESS" is obtained, otherwise spider returns the "spatial MSESS".

References
----------

Isotta, F. A., Begert, M., & Frei, C. (2019). Long‐term consistent monthly temperature and precipitation grid data sets for Switzerland over the past 150 years. Journal of Geophysical Research: Atmospheres, 124, 3783–3799. https://doi.org/10.1029/2018JD029910