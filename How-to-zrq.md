# Running quantiles

Compute quantiles for a given day within the base period (or reference period, usually a 30-year period) and an interval of plus/minus a number of days centered on that day. Reference publication for quantile elaboration is:

- Zhang, X., G. Hegerl, F. W. Zwiers, and J. Kenyon, 2005: Avoiding Inhomogeneity in Percentile-Based Indices of Temperature Extremes. J. Climate, 18, 1641–1651, https://doi.org/10.1175/JCLI3366.1. 

We assume that we have daily files and that the data are continuously available over the base period.

## How-to tips and tricks

### dates

`./spider.r 1990-12-30T00 --date2 2021-01-03T00 --zrq --zrq_date 1991-01-01 --zrq_inbase_begin 1991-01-01 --zrq_inbase_end 2020-12-31 --zrq_ndays 2`

* `zrq_date` is the day for which we want to compute the quantiles

* we will use the interval of plus/minus `zrq_ndays` around that day, considering all years from `zrq_inbase_begin` to `zrq_inbase_end` (e.g. we will use: 1990-12-30, 1990-12-31, 1991-01-01, 1991-01-02, 1991-01-03, 1991-12-30, 1991-12-31, 1992-01-01, 1992-01-02, 1992-01-03, ..., 2019-12-30, 2019-12-31, 2020-01-01, 2020-01-02, 2020-01-03)

* `date1` and `date2` give the maximum span of the time period that we will use to read the files, in this case the base period is from 1991-01-01 to 2020-12-31 but we allow the script to use dates from 1990-12-30T00 --date2 2021-01-03T00

### inbase and outbase
Inside the base period (inbase, `--zrq_inbase`) and outside it (outbase, `--zrq_outbase`), two different strategies are used for the computation of quantiles. 
The reason is the following. We use the data in the base period to compute quantiles, then when we compute a climate index (usually exceedance indices) that is based on these quantiles for a time series. Let us assume that the time series has some days within the base period and others outside it. Zhang et al. (2005) shows that we may have a bias (a "jump") between the climate index within the base period and outside it.
This bias can be reduced if we apply the strategy suggested in the paper.

Outbase quantiles (i.e. the quantiles to use for days that are outside the base period) are computed considering all data within the base period and the function `quantile(...,type=8,na.rm=T)`. For each quantile and day of a typical year, the output is one field (i.e. one value for each grid point that is valid for all years outside the base period).

Inbase quantiles (i.e. the quantiles to use for days that are inside the base period) are computed for each day inside the base period (i.e. for a 30-year period, this is about 11000 days, one output file for each day), without using the data corresponding to the year of a specific day (i.e. for 1991-01-01 we will never use data of the 5 days 1990-12-30, 1990-12-31, 1991-01-01, 1991-01-02, 1991-01-03). Instead, we go through a loop of 29 iterations (if we use a 30-year base period), when for each iteration we replace the data of the year we can't use with the data of one of the remaining years within the base period and -again- the function `quantile(...,type=8,na.rm=T)`. For each quantile and day of the base period, the output are 29 fields (i.e. 29 values for each grid point). The climate index for that specific day (e.g. R99pFRAC, Precipitation fraction due to extremely wet days ( percentile) (%) for 1991-01-01) is the mean of the 29 climate indices we will get considering the 29 values obtained with this procedure.

NOTE: climind uses inbase quantiles only for temperature and not for precipitation

### Thresholding
It is possible to exclude some data from the elaboration with the flags `zrq_r` and `zrq_b` (e.g. use only precipitation data greater than 1 mm, `zrq_r=1` and `zrq_b="above="`

### Perform elaboration only on some grid points
It is possible to specify the grid points on which to perform elaborations, from grid point `zrq_m1` to `zrq_m2`
