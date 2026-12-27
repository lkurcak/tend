[← Backlog](../BACKLOG.md)

# What winget asks of a package

winget's moderators held gud's first submission
([microsoft/winget-pkgs#450319](https://github.com/microsoft/winget-pkgs/pull/450319)) from
10 Oct to 18 Dec 2026, asking for one thing after another. tend's updates have gone through
without any of it so far, but they get the same review. The owner suggested settling it with
tend's next release, ahead of a policy for every published tool (forge-config's backlog).

What they asked of gud, and where tend stands:

- **Exit 0 when run without arguments.** Plain `tend` prints the help and exits 0 already, and
  forge's release workflow checks it.
- **The programs it needs, as dependencies.** gud runs `git`. tend runs only what the user
  tells it to, so it has none to declare.
- **A privacy policy, and its URL as `PrivacyUrl`** (their policy 1.5.1). tend has neither.

## To do

- `PRIVACY.md`, shaped like [gud's](https://github.com/lkurcak/gud/blob/main/PRIVACY.md), and a
  line in the README that links to it. Check each claim against the code. As of 1.0.1: tend
  opens no network connections of its own; it keeps each job in `~/.tend/jobs`, as JSON, with
  its command, arguments, working directory and hooks; it writes no logs, and only passes on
  what jobs print. Arguments are stored as typed, so a password or token among them sits there
  in plain text: the policy should say so. What a job itself sends or stores is its own
  program's doing.
- `PrivacyUrl` in the manifest. `komac update`, which the release runs, has no option for it,
  so add it by hand to the pull request that the release opens in winget-pkgs. Updates start
  from the last version's manifest (1.0.1 kept 1.0.0's descriptions), so once should do: check
  on the release after.
- `License`: 1.0.1's manifest says `Unlicense`, where 1.0.0's said `MIT OR Unlicense` and
  `Cargo.toml` says `Unlicense OR MIT`. Fix it in the same pull request, and see whether the
  next update undoes it: komac may take it from GitHub, which could want a fix in forge's
  workflow instead.
- Homebrew's formula is wrong in the same way (`Formula/tend.rb` in homebrew-tap): `license
  "Unlicense"`, which should be `any_of: ["Unlicense", "MIT"]`, and a description from before
  `Cargo.toml`'s, which the tap's README has too. Of the formulas for forge, gud, t-lang, typr and
  tend, only tend's has another license than its crate. That they match could be a forge check.
