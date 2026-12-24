# Backlog

## Now

## Later

- [What winget asks of a package](backlog/winget-fields.md), with the next release: a privacy
  policy, its `PrivacyUrl` in the manifest, and the license, which the manifest has half of.
- [A job that can't start, or prints a byte that isn't UTF-8, is dropped without a
  word](backlog/dropped-jobs.md): no message, no restart, exit 0, and in the second case the
  process is left running.
- [Stop the whole process tree](backlog/process-tree.md): on Linux and macOS a restart kills
  only the job's own process, so whatever it started keeps running (the README's `cargo run`
  leaves its server holding the port), and SIGINT or SIGTERM sent to tend alone leaves every
  job running.
- A hook's restart kills the old process only after the backoff's delay, up to 60 seconds in
  which it runs on, unread. Kill it first, then wait, in both restart arms of `src/job/run.rs`.
- [Keep a job's last output, and don't spin on a closed stream](backlog/run-loop-streams.md):
  output still in the pipe when a job exits is lost in about one run in eight, and hooks
  never see it; a job that closes stdout keeps tend at 100% CPU.
- [Small CLI bugs](backlog/cli-bugs.md): `delete --all --confirm --exclude keep` deletes
  `keep`; `list` writes color codes into pipes and under `NO_COLOR`; failing commands exit 0;
  a job name like `../x` is saved outside `~/.tend/jobs`.
- `tend list | head -1` panics once the pipe closes, as `println!` does. `tend run | head -1`
  aborts, and leaves the jobs that aren't printing running: a closed output should end `list`
  quietly, and stop the jobs in `run`.
- [Tests](backlog/tests.md): tend has none. First swap `dirs-next` (no release since 2020, ten
  crates in Cargo.lock) for `std::env::home_dir()`, so a test can move the home folder on
  Windows too. Then the job files that older versions wrote, job selection, and hooks.
- [Cleanup](backlog/cleanup.md): the job-selection arguments are copied into five commands,
  the stdout and stderr callbacks and the two restart arms are copies, commented-out code
  and an unused derive remain, and the README's build badge shows the release workflow.
- Light: in `Cargo.toml`, `exclude` the backlog and `CLAUDE.md` from the published crate, and
  take `tabled` with `std` alone, which drops `tabled_derive`. folktime, gud, split-paragraphs
  and t-lang package their notes too, so the first could be a forge check.
- Run as a daemon, and as a service on Windows, where
  [windows-service](https://github.com/mullvad/windows-service-rs) might help (was #47).
- An interactive mode, to start and stop jobs while tend runs (was #48).
- Templates that update the jobs made from them. Jobs re-apply theirs on load, but creating one
  also saves its hooks into the job, so old ones stay and each save adds them again (was #69).
- Health checks, to restart a job that hangs while looking alive, as `kubectl port-forward`
  does until a request times out on a dead connection (was #77).
- A Nix flake (was #78).
- A TUI (was #79).

## Done

- A second review of tend, which left five findings: four new items under Later, and what the
  fix in [process-tree.md](backlog/process-tree.md) missed.
- A version bump that lands on main releases tend, as the owner decided.
- A review of tend, which left five findings under Later and one decision for the owner.
