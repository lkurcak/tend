[← Backlog](../BACKLOG.md)

# Who releases tend, and when?

tend is published to crates.io, Homebrew and winget, and the bugs now under Later hurt people
who use it: a restart that leaves the old server holding its port, and a `delete` that
removes a job it was told to keep. Fixing them only helps once there's a release, and nothing
says who cuts one. tend's `release.yml` runs on `vX.Y.Z` tags alone ("merging releases
nothing", as #108 put it), and CLAUDE.md doesn't say how a release is made. A release is
public and can't be taken back (crates.io can yank a version, not delete it), so an agent
won't do it unasked. The last release is v1.0.1, from 9 Oct; since then main has had only
dependency bumps.

Your repos differ. auburn, forge and t-lang release when a version bump lands on main.
folktime, gud, split-paragraphs and tend wait for a tag. Whatever you pick, CLAUDE.md will
say it under Decisions.

## Options

Choose one.

1. **Release when a version bump lands.** release.yml takes forge's `branches: [main]` and
   `workflow_dispatch` triggers, as auburn, forge and t-lang have. A pull request that
   changes what users get also bumps Cargo.toml's version (the patch number for a fix), and
   landing it publishes to crates.io, GitHub, Homebrew and winget. Every fix reaches users
   the day it lands, and the bump is in the reviewed diff.
2. **Agents tag releases.** The triggers stay as they are. Once fixes that users would
   notice have landed, a session bumps the version in its own pull request, lands it, and
   pushes the `vX.Y.Z` tag. It reaches users the same way, one step later, and a session
   decides when enough has landed to be worth a release.
3. **You release.** Agents land fixes and nothing more. When fixes are waiting, they add
   "Owner: release tend" to Now. Nothing ships without you, and fixes wait until you do.

## Pick

1: the fixes reach users when they land, the version bump is reviewed with the change, and
it's the shape forge's caller template already offers and three of your repos use.
