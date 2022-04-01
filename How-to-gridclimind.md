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

Nordic heat wave
----------------
