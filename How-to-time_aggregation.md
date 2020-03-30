More than one gridded field is specified and the output is an aggregation over time of these fields.

Two modes are available: _--time_aggregation_ and _--time_aggregation_online_.
_--time_aggregation_ read all the fields, then aggregate.
_--time_aggregation_online_ read one field, update the aggregation, read the next field and so on (save memory).

The aggregation is carried out if the fraction of gridded field available with respect to the total is greater than _--frac_ (default 0.9 or 90%).

Available options, applied on a gridpoint by gridpoint fashion.

| --time_fun | description |
|------|-------------|
| sum | total sum |
| mean | mean |
| precise_mean | similar to 'mean'. Difference is that a temporal interpolation is done before averaging. |
| max | maximum |
| min | minimum |
| count | count occurrences, given a condition |
| freq | compute frequency of occurrence, given a condition |
| radar_mean | same as mean |

Special command line arguments:

* --fun_weights. weights used in case of a weighted average is needed.
* --r an --b. used together with --count and --freq. Specify thresholds (--r) and condition (--b) that defines the event to check for occurrence. --b is one of 'below' (< x), 'below=' (<= x), '=within' (<= x <), 'within' (< x <), 'within=' (< x <=), '=within=' (<= x <=), 'above' (> x), or 'above=' (>= x). --r are one or two values (in case of --b is 'within').
* --precise_mean. aggregation is a gridpoint by gridpoint average. Diffrence to mean is that a temporal interpolation is done before averaging.
