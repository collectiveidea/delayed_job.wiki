By default, DelayedJob reschedules erroring jobs in 5 seconds + N ** 4, where N is the number of attempts.

_These figures assume the job always runs on schedule (at `run_at` time) and runs in 0 seconds._

|Number of attempts (N)|Delay|Cumulative delay|
|----------------------|-----|----------------|
|1|6s|6s|
|2|21s|27s|
|3|86s||
|4|261s|s|
|5|630s|s|
|6|1,301s|s|
|7|2,406s|s|
|8|4,101s|s|
|9|6,566s|s|
|10|10,005s|s|
|11|14,646s|s|
|12|20,741s|s|
|13|28,566s|s|
|14|38,421s|s|
|15|50,630s|s|
|16|65,541s|s|
|17|83,526s|s|
|18|104,981s|s|
|19|130,326s|s|
|20|160,005s|s|
|21|194,486s|s|
|22|234,261s|s|
|23|279,846s|s|
|24|331,781s|s|
|25|390,630s|s|