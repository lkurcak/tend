[← Backlog](../BACKLOG.md)

# Stop the whole process tree

On Linux and macOS, tend leaves processes running in two ways. Both were reproduced on Linux
against a scratch `HOME`; macOS runs the same code.

**A restart kills only the job's own process.** `terminate_process` (`src/job/run.rs`) calls
`start_kill()`, which sends SIGKILL to the child alone, so whatever the child started lives
on. A job `sh -c 'echo restart-me; sleep 4343; true'`, with a hook that restarts it on
`restart-me` and `--restart-strategy immediate`, left 3,149 `sleep 4343` processes behind
after two seconds. With the default backoff it leaks one per restart, which is still enough
to hurt: the README's `tend create api cargo run` kills `cargo` and leaves the server it
started running, holding its port, so the next one can't bind. On Windows each job runs in a
`JobObject`, which kills the whole tree.

**Stopping tend kills nothing unless the terminal did.** On SIGINT, `run()` (`src/run.rs`)
sends each job its cancel message, then calls `join_set.shutdown()`, which aborts the tasks
before they get to the kill in `wait_for_something`. Nothing sets kill-on-drop, so the
children outlive tend. SIGTERM isn't handled at all. `kill -INT` or `kill -TERM` sent to tend
alone (from `setsid`, as a service manager or a script would) left `sleep 4242` running both
times. Ctrl+C in a terminal hides this, because the terminal sends SIGINT to the children too.

The two are tied. The commented-out `ProcessGroup::leader()` in `create_repeated_process`
would fix the first, and the note beside it ("made the subprocesses detach") is the second:
in a group of its own, a job no longer gets the terminal's Ctrl+C, and tend's own stop path
never killed it.

## The fix

- Make stopping wait for the jobs: after sending cancel, drain `join_set` with a deadline
  instead of aborting it, and abort only what's left after the deadline.
- Handle SIGTERM beside Ctrl+C on Unix (`tokio::signal::unix`), and SIGHUP too: once jobs
  have process groups of their own, closing the terminal no longer reaches them.
- Then put each job in `ProcessGroup::leader()` on Unix, so that `start_kill()` signals the
  group (`killpg`).
- Every kill is SIGKILL, which gives a job no chance to clean up. SIGTERM to the group first,
  with a few seconds' grace before SIGKILL, fits in the same change.

A scratch copy with the `ProcessGroup::leader()` line put back showed two things the fix has
to handle as well:

- **A job that reads the terminal hangs.** Jobs inherit tend's stdin, and a process group in
  the background is stopped (`SIGTTIN`) when it reads the terminal: `sh -c 'read x'` sat in
  state `T` until it was killed. Give jobs `Stdio::null()` as stdin, which cured it: they read
  end of file. Nothing can then be typed into a job, but with several running, which of them
  got the line was a matter of luck anyway.
  Only on Unix, though: Windows' `timeout` refuses to run without a console to read ("Input
  redirection is not supported"), and the `cmd` example in EXAMPLES.md waits with it.
- **A job that exits by itself gets an error.** `terminate_process` signals it all the same,
  and with its group gone, tend prints "failed to stop process: No such process". Skip the
  kill's error then, but not the kill: what the job left running is still in the group.

Stopping also has to cut a restart's delay short. Both restart arms sleep, for up to 60
seconds, without listening for the cancel message, so a job in its delay would hold up tend's
exit until the deadline.

Land it with integration tests (the harness is in [tests.md](tests.md)) that count what's
left running after a hook restart, and after SIGINT and SIGTERM sent to tend alone. The
daemon item under Later needs this first.
