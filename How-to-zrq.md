# Running quantiles

Compute quantiles for a given day within the base period (or reference period) and an interval of plus/minus a number of days centered on that day. Reference publication for quantile elaboration is:
- Zhang, X., G. Hegerl, F. W. Zwiers, and J. Kenyon, 2005: Avoiding Inhomogeneity in Percentile-Based Indices of Temperature Extremes. J. Climate, 18, 1641–1651, https://doi.org/10.1175/JCLI3366.1. 

## How to

- dates

> ``./spider.r 1990-12-29T00 --date2 2021-01-02T00 --zrq --zrq_date 1991-01-01 --zrq_inbase_begin 1991-01-01 --zrq_inbase_end 2020-12-31``

> ```date1``` and ```date2```
