spider process data over a specified time period.
The first argument in the command line is the beginning of the time period.

The timestamp for the output is --date_out (format is --date_out.format). If --date_out is "none" then date1 is used.

Ways to specify the time period (examples):

* standard
  * `spider.r 1999-01-01T12 --date2 2021-12-31T10 --date.format "%Y-%m-%dT%H" --time_step 1 --time_unit hours ... `
* select just some months within the specified interval
  * `spider.r 1999-01-01T12 --date2 2021-12-31T10 --date.format "%Y-%m-%dT%H" --time_step 1 --time_unit days --date_filter_by_month 1 12 2 ...`
* time sequence specified in an alternative way
  * `spider.r 1999-01-01T12 --date2 none --date.format "%Y-%m-%dT%H" --time_step 1 --time_n_prev 12 ...`
* time sequence specified in an alternative way again
  * `spider.r 1999-01-01T12 --date2 none --date.format "%Y-%m-%dT%H" --time_step 1 --time_n_succ 12 ...`
* read the time sequence from the input netcdf file (assuming the user is specifying just one file)
  * `spider.r none --ffin_date.format "%Y-%m-%dT%H" ...`
* read the time sequence from an input text file
  * `spider.r none --ffin_date.format "%Y-%m-%dT%H"  --ffin_date.file file_with_dates.txt ...`

