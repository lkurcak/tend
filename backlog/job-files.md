[← Backlog](../BACKLOG.md)

# A save that fails empties the job's file

`Job::save` (`src/job/io.rs`) truncates the job's file and then writes into it. Reproduced on Linux
against a scratch `HOME`, with writes made to fail by `ulimit -f 0`. A full disk or a quota can
fail them too (not tried: emptying the file may free just enough room for it), and a tend killed
between the two leaves the same empty file.

- **`tend disable a` left `a` at 0 bytes and exited 0**, as `enable` and `disable` drop the save's
  error. With `--all`, or no name at all, that's every job.
- **`tend edit a hook list` emptied it too.** It only prints, but `main.rs` saves the job after
  every `edit`.
- **`tend create n …` that failed left an empty `n`**, so the next try says "Job already exists".
- **Another tend can read a file half-written.** With `enable --all` in a loop beside it, about 1
  `list` in 5 said that a job "could not be loaded"; `run` would leave it out.

## The fix

- Write to a temporary file and rename it over the job's. Keep it out of `~/.tend/jobs`, where every
  file is taken for a job: `~/.tend` itself is on the same disk.
- `create` without `--overwrite` still has to refuse a name that's taken, so it keeps `create_new`,
  and removes its file if the write fails.
- `hook list` returns before the save.
- `enable` and `disable` report a failed save and exit 1 (number 3 in [cli-bugs.md](cli-bugs.md)).
- On Unix, create the files with mode 0600. They're 0644 now, and arguments are saved as typed,
  passwords and tokens included.

Land it with tests of the job's file after a save that fails, and of `hook list` leaving the file
as it was.
