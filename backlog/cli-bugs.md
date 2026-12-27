[← Backlog](../BACKLOG.md)

# Small CLI bugs

Each was reproduced against a scratch `HOME`, and each wants a test from the harness in
[tests.md](tests.md).

1. **`tend delete --all --confirm --exclude keep` deletes `keep`.** With `--all` and no
   `--group`, `main.rs` calls `Job::delete_all_unchecked()`, which ignores the filter. The
   exclusion should hold, as it does for `list` and `run`.
2. **Color codes go where they shouldn't.** `Job::list` (`src/job/io.rs`) colors the table with raw
   escape codes unless `--no-color` is given, so they get into pipes, and show under `NO_COLOR`. The
   rest goes through `colored`, which looks at stdout alone: `tend list 2>err.txt` typed in a
   terminal writes codes into the file. On Windows 10's own console they'd show as text, as
   `colored`'s docs say, unless a program calls its `set_virtual_terminal`, and tend doesn't (read,
   not tried).
   Swap `colored` for `anstream` and `anstyle`, which clap brings in already: `anstream`'s `println!`
   and `eprintln!` in place of std's look at each stream and at `NO_COLOR`, and set up Windows'
   console. `ColorChoice::Never.write_global()` is `--no-color`. On Linux, a scratch copy got all of
   the above right, passed clippy, and had one crate fewer in Cargo.lock. It also takes a job's own
   colors out of what goes into a pipe.
3. **Failing commands exit 0.** `create` of a job that already exists prints "Job already
   exists" and exits 0. `list` prints its error and exits 0. `enable`, `disable` and `delete`
   drop save and delete errors (`let _ =`), and say nothing when a name matches no job. A
   script can't tell that any of these failed. `run` exits 1 when no enabled job matched, but
   0 when a job couldn't start ([dropped-jobs.md](dropped-jobs.md)).
4. **A job name is used as a path.** `tend create ../x echo` exits 0 and writes `~/.tend/x`,
   outside the jobs folder, where `list` never finds it. An absolute name writes the job at
   that path. Refuse names that hold a path separator or are `.` or `..`.
5. **`tend disable` with nothing after it disables every job**, and says nothing. A bare
   `tend enable` then turns on the ones that were off on purpose too. `delete` asks for a name,
   `--group`, `--job` or `--all` (its `ArgGroup` in `src/args.rs`): these two should as well.
6. **`--template` overrides `--restart-strategy`.** `create -t port-forward --restart-strategy
   immediate` saves `ExponentialBackoff`, as `apply_template` sets it, on every load too. What the
   user asked for should win.
7. **`run` doesn't say which jobs it leaves out.** `run --job a b`, with `b` disabled or not there,
   runs `a` and exits 0. It should name `b`.
8. **`tend list --no-color` is refused**, and so is `run --verbose`: both options only work before
   the command, and no command's help lists them. `global = true` would do, once `create` can tell
   its own options from the job's ([create-options.md](create-options.md)): before that, it would
   take a job's `-v` too.
9. **`list` has no order.** It shows jobs as the folder gives them, which on Linux was redis, auth,
   api, postgres, web, worker. Sort them by name.
10. **Any file in the jobs folder is a job.** An editor's backup, `web~`, is a second `web`: `run web`
    starts both, and `disable web` and `delete web` leave the backup, which then runs on its own. A
    file name that isn't UTF-8 makes `list` and `run` panic. Four loops in `src/job/io.rs` read the
    folder: have one function do it, sorted for number 9, that skips a file not named like the job in
    it and says so. `delete` still has to remove a job that doesn't load, by its file's name.
11. **`hook create` takes a name that's in use.** The job then has two hooks called that, and `hook
    delete` removes both. Refuse it, as `create` does for jobs.
