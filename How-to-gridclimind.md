Compute climate indices on a grid ( `gridclimind` ).

List of climate indices (`gridclimind_index`)
-----------------------

| index  | description |
|-------|-------------|
| quantile | `which_quantile`-th quantile (note: need all dataset in memory)|
| metnoheatwave | Nordic heat wave definition is 5 day mean of daily min at 16 C or more and 5 day mean of daily max at 28 C or more |
| degree_days_sum | degree day sum (threshold `degday_r` and condition `degday_b`). note: degree_days_sum = temp - degday_r where condition is true. |
| degree_days | count the number of days where the condition is true (threshold `degday_r` and condition `degday_b`) |
| prcptot | total accumulated precipitation (threshold `prcptot_r` and condition `prcptot_b`) |
| freq | count the number of occurrences, given threshold `freq_r` and condition `freq_b`. If `freq_r` is NA, then count NAs. If `freq_as_perc` is TRUE, then the frequencies are returned as (freq / total * 100) |
| HD17 | Heating degree days (sum of (17-TG)) |
| rx5day | Highest 5-day precipitation amount |
| sdii |  Simple daily intensity index (mm/wet day). Let RRwj be the daily precipitation amount for wet day w (RR >= 1 mm) of period j. Then the mean precipitation amount at wet days is given by: SDIIj = SUM w=1,W of (RRwj / W) |
| maxcons |  maximum number of consecutive occurrences that satisfy a specific condition. Parameters: threshold `maxcons_r` and condition `maxcons_b`. |