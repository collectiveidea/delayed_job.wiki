To setup this command, see the ["Running Jobs" section of the README](https://github.com/collectiveidea/delayed_job?tab=readme-ov-file#running-jobs).

Here is the command line detailed help :

    Usage: bin/delayed_job [options] start|stop|restart|run|status
    -h, --help                       Show this message
    -e, --environment=NAME           Specifies the environment to run this delayed jobs under (test/development/production).
        --min-priority N             Minimum priority of jobs to run.
        --max-priority N             Maximum priority of jobs to run.
    -n, --number_of_workers=workers  Number of unique workers to spawn
        --pid-dir=DIR                Specifies an alternate directory in which to store the process ids.
        --log-dir=DIR                Specifies an alternate directory in which to store the delayed_job log.
    -i, --identifier=n               A numeric identifier for the worker.
    -m, --monitor                    Start monitor process.
        --sleep-delay N              Amount of time to sleep when no jobs are found
        --read-ahead N               Number of jobs from the queue to consider
    -p, --prefix NAME                String to be prefixed to worker process names
        --queues=queues              Specify which queue DJ must look up for jobs
        --queue=queue                Specify which queue DJ must look up for jobs
        --pool=queue1[,queue2][:worker_count]
                                     Specify queues and number of workers for a worker pool
        --exit-on-complete           Exit when no more jobs are available to run. This will exit if all jobs are scheduled to run in the future.
        --daemon-options a, b, c     options to be passed through to daemons gem

Example :

    ### For Rails 3 or earlier use script/delayed_job

    # Runs worker in foreground
    RAILS_ENV=production script/delayed_job run

    # Runs two workers in separate background processes.
    RAILS_ENV=production script/delayed_job -n 2 start
    RAILS_ENV=production script/delayed_job stop

    # Set the --queue or --queues option to work from a particular queue.
    RAILS_ENV=production script/delayed_job --queue=tracking start
    RAILS_ENV=production script/delayed_job --queues=mailers,tasks start

    # Use the --pool option to specify a worker pool. You can use this option multiple times to start different numbers of workers for different queues.
    # The following command will start 1 worker for the tracking queue,
    # 2 workers for the mailers and tasks queues, and 2 workers for any jobs:
    RAILS_ENV=production script/delayed_job --pool=tracking --pool=mailers,tasks:2 --pool=*:2 start

    # Runs all available jobs and then exits
    RAILS_ENV=production script/delayed_job start --exit-on-complete
    # or to run in the foreground
    RAILS_ENV=production script/delayed_job run --exit-on-complete

