[← Backlog](../BACKLOG.md)

# After a long outage, a job waits 60 seconds at every restart for hours

With the default strategy, the delay before a restart grows with a count of the restarts so far: 0,
0, 0, 1, 2, 4, 8, 15 and 30 seconds, then 60. The count goes on growing after that, one a restart
(`backoff_restart_count` in `src/job/run.rs`), and a run of a minute or more takes off only one for
each minute it lasted. So a job has to run about as long as it was down before its delays get
shorter. A port forward that failed all night, for 8 hours, is at about 480 in the morning, and
waits a minute whenever it exits until it has run for about 8 hours.

Reproduced on Linux with a scratch copy that counts milliseconds for seconds: a job failed 200 times
at once, then ran for 20 minutes at a time. It still waited 60 seconds after its seventh such run,
with the count at 64.

Restarts by a `fast-restart` hook have a count of their own, which one run of a minute sets back to 0.

## The fix

Stop the count at the end of the table, so that 9 or 10 minutes of running always clear it. The
message's "attempt #481" uses the same number: count the attempts apart from it.

Both counts, their tables and the recovery fit in one small type that takes how long the job ran and
gives the next delay. Then the tests need no waiting: the delays grow as above, and after 500
failures a run of 10 minutes brings the next one back to 0. It also takes out most of what the two
restart arms repeat ([cleanup.md](cleanup.md)).

Neither the README nor `create --help` says how long the delays are. Say it in the README, with
`--restart-strategy immediate` as the way to have none.
