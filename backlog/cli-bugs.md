[← Backlog](../BACKLOG.md)

# Small CLI bugs

Each was reproduced against a scratch `HOME`, and each wants a test from the harness in
[tests.md](tests.md).

1. **`tend delete --all --confirm --exclude keep` deletes `keep`.** With `--all` and no
   `--group`, `main.rs` calls `Job::delete_all_unchecked()`, which ignores the filter. The
   exclusion should hold, as it does for `list` and `run`.
2. **`tend list` writes color codes into pipes and under `NO_COLOR`.** `Job::list`
   (`src/job/io.rs`) colors the table with raw escape codes unless `--no-color` is given.
   Everything else goes through `colored`, which checks both, so `list` should ask
   `colored::control::SHOULD_COLORIZE` instead of the flag.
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
