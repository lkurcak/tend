[← Backlog](../BACKLOG.md)

# Cleanup

None of this changes what tend does, so it should come after the tests in
[tests.md](tests.md).

- **Job selection is written out five times.** `name`, `--all`, `--group`, `--job` and
  `--exclude`, with their conflicts, are copied into `List`, `Run`, `Enable`, `Disable` and
  `Delete` in `src/args.rs`, about 30 lines each. Then they're passed one by one to
  `standard_job_filter`, which ignores `all`. One struct, `#[command(flatten)]`ed into each,
  with a method that returns the `Filter`, would do it once. The help texts would share one
  wording, so compare each command's `--help` before and after.
- **Copies in the run loop.** `stdout_line_callback` and `stderr_line_callback`
  (`src/job/event.rs`) differ only in which `Stream` values match: one function that takes
  the stream would do. The `RestartCommand` and `FastRestartCommand` arms of
  `create_repeated_process` differ only in the delay table, the counter and the word
  "quickly".
- **What nothing uses.** `Event` derives `clap::Parser`, but `args.rs` has its own `JobHook`;
  without the derive, a scratch copy built and passed clippy. `iterate_job_names_filtered`
  takes a `_verbose` it never reads. `job.rs` imports tokio and folktime items it doesn't
  use, only so that `run.rs` can import them from `super`. Commented-out code: the `program`
  color in `colors.rs`, `to_writer` in `io.rs`, `inner_child` in `run.rs`, `FinishedSuccess`
  and `FinishedFailure` in `event.rs`, the `float_arithmetic` lint in `main.rs`. The TODO on
  `Event` says `RestartStrategy` where it means `RestartBehavior`, the type of `Job::restart`.
  The `#[allow(clippy::unsafe_derive_deserialize)]` on `Job` looks dead but isn't: clippy
  fails without it.
- **The README's "Build status" badge shows the release workflow**, which on most
  pushes finds no new version and does nothing, so it says little about the build.
  `actions/workflows/ci.yml/badge.svg` shows CI. folktime and split-paragraphs use the same
  old-style badge URL, so this could be a forge check: a README's badges should name a
  workflow the repo has, and its CI.
