[← Backlog](../BACKLOG.md)

# Tests

tend has none: `cargo test` runs 0. The bug items above it under Later each bring their own
tests; this one covers what's left. What matters most there is the job files. Users keep
theirs in `~/.tend/jobs` across upgrades, and nothing checks that what an older tend wrote
still loads. `enabled`, `restart`, `restart_strategy`, `event_hooks` and `template` were
added with serde defaults, and a renamed field or a changed enum spelling would drop jobs
with "could not be loaded".

CI runs `cargo test` on Linux, macOS and Windows for every pull request, on GitHub's runners,
each a fresh VM. So tests in the repo cover Windows without VMs of our own. What they can't
show, such as Ctrl+C in a real console, the owner can try on their Windows PC (offered in Dec
2026): that's an "Owner: in a session on the PC: …" item when a change needs it.

- **First, `dirs-next` out.** tend uses it only for `home_dir()`. It has had no release since
  2.0.0 in 2020, and it brings ten crates into Cargo.lock, old `winapi` and `thiserror` 1
  among them. `std::env::home_dir()` does the same and is no longer deprecated since Rust 1.87
  (tend's MSRV is 1.90). With the swap, a scratch copy passed clippy with `-D warnings`.
  It matters for the tests: on Windows `dirs-next` asks the OS for the profile folder and
  reads no variable, while std reads `USERPROFILE` first, so only with std can a test point
  Windows at a temp folder. On Unix both read `HOME`. circuits uses `dirs-next` too.
- **A harness:** integration tests in `tests/` that run the built binary
  (`env!("CARGO_BIN_EXE_tend")`) with `HOME` (and `USERPROFILE`) pointing at a temp folder,
  the way the review checked each bug. Jobs that run need a program on every OS: `sh` on
  Unix and `cmd` on Windows, or a small helper binary built for the tests.
- **Job files:** a file as 1.0.1 writes it, with every field, loads and runs, and so does one
  without the fields that have defaults.
- **Selection:** a name, `--all`, `--group`, `--job` and `--exclude` pick the right jobs in
  `list`, `run`, `enable`, `disable` and `delete`, disabled jobs included. That includes jobs
  that fail to load, which `delete` removes by file name.
- **Hooks and restarts:** a hook on stdout, stderr or either runs its action, and `--restart`
  decides what happens after success and after failure. The delays are whole seconds, so
  these want the `immediate` strategy; the backoff table can be tested as a function.
