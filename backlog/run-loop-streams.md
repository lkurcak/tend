[← Backlog](../BACKLOG.md)

# Keep a job's last output, and don't spin on a closed stream

Both bugs come from the `tokio::select!` in `wait_for_something` (`src/job/run.rs`), which
runs once per line of output. Both were reproduced against a scratch `HOME`.

**Output still in the pipe when the job exits is lost.** When the `process.wait()` branch
wins the select while lines are still unread, the loop restarts or stops the job and drops
its readers. A job that prints 3,000 lines and exits (`--restart never`) printed fewer than
that in 4 runs of 30, once only 1,011. The lost lines are often the ones that say why the job
exited, and hooks never see them.

**A closed stream spins a core.** At end of file, `next_line()` gives `None`, which comes
back as `ControlFlow::Nothing`, and the next select finds the same stream ready at once. A job
that closes stdout and keeps running (`sh -c 'exec 1>&-; sleep 3'`) held tend at 100% CPU
until it exited. With stdout open, tend used none.

## The fix

Keep a done flag for each stream and turn its branch off at end of file (`if !stdout_done`
in the select). When the process exits, read what's left of both streams before acting on
the exit, with a short deadline: a grandchild that inherited the pipe can hold it open
indefinitely.

Land it with integration tests (the harness is in [tests.md](tests.md)): every line of a
burst arrives, run enough times to catch the race, and tend's CPU time stays near zero while
a job with a closed stream runs.
