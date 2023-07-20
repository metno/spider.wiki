# Running quantiles with Bootstrapping

Compute quantiles for a given day within the base period (or reference period, usually a 30-year period) and an interval of plus/minus a number of days centered on that day. Use a bootstrapping procedure to take into account that we are using a finite sample.

We assume that we have daily files and that the data are continuously available over the base period.

## How-to tips and tricks

### dates

`./spider.r 1990-12-30T00 --date2 2021-01-03T00 --rqb --rqb_date 1991-01-01 --rqb_inbase_begin 1991-01-01 --rqb_inbase_end 2020-12-31 --rqb_ndays 2`

* `rqb_date` is the day for which we want to compute the quantiles

* we will use the interval of plus/minus `rqb_ndays` around that day, considering all years from `rqb_inbase_begin` to `rqb_inbase_end` (e.g. we will use: 1990-12-30, 1990-12-31, 1991-01-01, 1991-01-02, 1991-01-03, 1991-12-30, 1991-12-31, 1992-01-01, 1992-01-02, 1992-01-03, ..., 2019-12-30, 2019-12-31, 2020-01-01, 2020-01-02, 2020-01-03)

* `date1` and `date2` give the maximum span of the time period that we will use to read the files, in this case the base period is from 1991-01-01 to 2020-12-31 but we allow the script to use dates from 1990-12-30T00 --date2 2021-01-03T00

### Bootstrapping as a stratgy to avoid the jump beetween the inbase and the outbase periods
As shown by Zhang et al. (2005), we may have a bias (a "jump") between the climate index inside the base period (inbase) and outside it (outbase).
This bias can be reduced if we apply bootstrapping. The quantiles are computed considering all data within the base period and the function `quantile(...,type=8,na.rm=T)` . For each quantile and day of a typical year, the output is one field (i.e. one value for each grid point that is valid for all years outside the base period).

### Thresholding
It is possible to exclude some data from the elaboration with the flags `rqb_r` and `rqb_b` (e.g. use only precipitation data greater than 1 mm, `rqb_r=1` and `rqb_b="above="`

### Perform elaboration only on some grid points
(NOT SURE IF THIS IS IMPLEMENTED) It is possible to specify the grid points on which to perform elaborations, from grid point `rqb_m1` to `rqb_m2`
