spider process data over a specified time period.

The only mandatory argument in the command line is the beginning of the time period or ''date1''.

In the following: 
* Specification of the input time period
* Specification of the output time stamp(s)

Specification of the input time period
--------------------------------------

Ways to specify the time period (examples):

* standard (all hours from 1999-01-01 12:00 UTC to 2021-12-31 10:00 UTC)
  * `spider.r 1999-01-01T12 --date2 2021-12-31T10 --date.format "%Y-%m-%dT%H" --time_step 1 --time_unit hours ... `
* select just some months within the specified interval (sequence of hours from 1999-01-01 12:00 UTC to 2021-12-31 10:00 UTC but only for January, December and February)
  * `spider.r 1999-01-01T12 --date2 2021-12-31T10 --date.format "%Y-%m-%dT%H" --time_step 1 --time_unit hours --date_filter_by_month 1 12 2 ...`
* time sequence specified in an alternative way (hours from 1999-01-01 01:00 UTC to 1999-01-01 12:00 UTC)
  * `spider.r 1999-01-01T12 --date2 none --date.format "%Y-%m-%dT%H" --time_step 1 --time_n_prev 12 --time_unit hours ...`
* time sequence specified in an alternative way again (hours from 1999-01-01 12:00 UTC to 1999-01-01 23:00 UTC)
  * `spider.r 1999-01-01T12 --date2 none --date.format "%Y-%m-%dT%H" --time_step 1 --time_n_succ 12 --time_unit hours ...`
* read the time sequence from the input netcdf file (assuming the user is specifying just one file)
  * `spider.r none --ffin_date.format "%Y-%m-%dT%H" ...`
* read the time sequence from an input text file
  * `spider.r none --ffin_date.format "%Y-%m-%dT%H"  --ffin_date.file file_with_dates.txt ...`
* case of one time step per file, then specify a time sequence to build up the file names but ignore the timestamp in the file:
  * `spider.r 1999-01-01T12 --date2 2021-12-31T10 --date.format "%Y-%m-%dT%H" --time_step 1 --time_unit hours --one_timestep_for_file ...`
* time sequence specified as a sequence of dates that is repeated every year (e.g. timestamps 1991-01-01 06:00 UTC, 1991-01-02 06:00 UTC ... 1991-01-30 06:00 UTC. Then, the same dates but for 1992, 1993, and so on. The last timestamps are for the same dates but for 2020)
  * `spider.r 1991-01-15T06 --date2 2020-12-31T23 --date.format "%Y-%m-%dT%H" --time_step 1 --time_unit day --time_n_prev 15 --time_n_succ 16 ...` 



Specification of the output time stamp(s)
-----------------------------------------

The timestamp for the output is --date_out (format is --date_out.format).
If --date_out is "none" then date1 is used.

Sometimes it is needed to specify an sequence of time stamps for the output file (e.g. _--time_cat_ mode).
Examples:

* 12 time steps on the output file, from the December the 12th 2021 10:00 to twelve hour before (or after)
  * `spider.r ... --date_out 2021-12-31T10 --date_out.format "%Y-%m-%dT%H" --date_out_time_step 1 --date_out_time_unit hours  --date_out_time_n_prev(succ) 12 ... `
* same as the previous point, but with a time bounds:
  * `spider.r ... --date_out 2021-12-31T10 --date_out.format "%Y-%m-%dT%H" --date_out_time_step 1 --date_out_time_unit hours  --date_out_time_n_prev 12 --time_bnds_string "_12 hours" ... `



