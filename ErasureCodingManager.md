The `ErasureCodingManager.ErasureCodingMonitor` is a daemon thread responsible for the management of erasure coded files in HopsFS.
Its main tasks are to schedule and execute, either as local thread or mapreduce jobs, computation of parity blocks (encodings) and repairs to restore both source and parity blocks.
To do so, it periodically executes a pipeline that:

1. Checks active encodings
2. Schedules encodings
3. Checks active repairs
4. Schedules source repairs
5. Schedules parity repairs
6. Does garbage collection of parity blocks of deleted files
7. Checks for revoked files (files that should be no longer erasure coded)
