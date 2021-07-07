By default, DelayedJob reschedules erroring jobs in 5 seconds + N ** 4, where N is the number of attempts.

_These figures assume the job always runs on schedule (at `run_at` time) and runs in 0 seconds._

|Number of attempts (N)|Delay|Cumulative delay|
|----------------------|-----|----------------|
|1|6s|6s|
|2|21s|27s|
|3|86s||
||s|s|
||s|s|
||s|s|
||s|s|
||s|s|