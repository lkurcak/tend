[← Backlog](../BACKLOG.md)

# A job that can't start, or prints a byte that isn't UTF-8, is dropped without a word

`create_repeated_process` (`src/job/run.rs`) hands its errors up with `?`, and `run()`
(`src/run.rs`) only looks at whether `join_next()` gave `None`, never at the result inside.
So any error ends the job for good, whatever its `--restart` says. tend prints nothing, not
even with `--verbose`, goes on with the other jobs, and exits 0 in the end. Each of these was
reproduced on Linux against a scratch `HOME`:

- **One byte that isn't UTF-8.** `next_line()` fails on it. A job that ran
  `printf "caf\351\n"; sleep 47` was let go of there: tend exited 0 and left it running, with
  no hooks and no restarts. Windows is likely to meet this more, as console programs there
  often write in the system's code page (not tried).
- **The program is missing at a restart.** A server's binary was gone for 1.5 seconds, as it
  can be while it's rebuilt, just as tend restarted it. The job never came back, and the
  others ran on.
- **The program was never there** (a typo), or the job's working directory has been deleted.
  `tend run` prints nothing and exits 0.

## The fix

- Read bytes, and turn each line into text with `String::from_utf8_lossy`. In
  `wait_for_something`, `split(b'\n')` and `next_segment()` can stand in for `lines()` and
  `next_line()`: like them, they keep a half-read line when another branch of the select wins.
  They leave the `\r` of a Windows line end in place, so strip it.
- A job that fails to start says so, with the program and the error, and then counts as one
  that failed: `--restart` decides whether it's tried again, with the usual backoff.
- `run()` prints any other error a job's task ends with, beside the job's name, and tend then
  exits 1.

[run-loop-streams.md](run-loop-streams.md) changes the same select, so the two are best done
one right after the other. Land it with integration tests (the harness is in
[tests.md](tests.md)): a line that isn't UTF-8 is printed and the job goes on, a program that
appears only after the first try gets started, and one that's missing under `--restart never`
gives a message and exit 1.
