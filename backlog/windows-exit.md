[← Backlog](../BACKLOG.md)

# On Windows, a job's exit now waits for everything it started

process-wrap 11, on `main` since #113 and in no release yet, changed what waiting on a
`JobObject` means. tend 1.0.1 has 10.0.1.

- **10.0.1:** `wait()` returned as soon as the job's own process had exited. It meant to wait for
  the rest, but took the first message queued on the completion port as the sign that they were
  gone. tend then killed what was left, and restarted the job.
- **11.0.0 and later:** `wait()` goes on until the job object is empty ("Wait until every process
  in the job has exited" in its changelog, with a test for a descendant that outlives the leader).

So from the next release, a job on Windows that exits but leaves something running (a build
daemon, a server it put in the background) is taken to be running until that ends too: no "process
exited", and no restart. On Linux and macOS tend waits for the job's own process alone.

This comes from reading both versions' `tokio/job_object.rs` and `windows.rs`: it hasn't been tried
on Windows. So start with the test, which CI runs there.

## The fix

In `wait_for_something` (`src/job/run.rs`), wait for the job's own process,
`process.inner_mut().wait()`, in place of `process.wait()`. `terminate_process` still kills the
whole job object after that, and waits until it's empty. On Linux a scratch copy with that line
built and ran as before, and it's also what the process groups of
[process-tree.md](process-tree.md) want.

The test, for every OS (the harness is in [tests.md](tests.md)): a job whose process starts a
long sleep in the background and exits is seen to exit at once. On Windows, the sleep is gone
after that.
