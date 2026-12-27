[← Backlog](../BACKLOG.md)

# `create` takes the job's own options for tend's

tend looks for its own options in the whole of `tend create NAME PROGRAM ARGS…`, after the program
too. An option it doesn't know is refused, with a tip to put `--` before it. One it shares with the
program is taken without a word, and exits 0:

| Typed | Saved |
| --- | --- |
| `tend create types tsc -w` | `tsc`, without its watch mode, so it's restarted for ever |
| `tend create dev npm run dev -w packages/app` | `npm run dev packages/app` |
| `tend create up npm i -g pkg` | `npm i`, in the group `pkg` |

`-w` is `--overwrite` here and "watch" in much of what people run while they develop. So the first
two also replace a job of the same name, where `create` would have refused to. `-r`, `-t` and `-h`
clash as well, but mostly end in an error or the help.

## The fix

Refuse tend's options after the program, as unknown ones are already, and say both ways out: "put
tend's options before the job's name, or `--` before the program's". clap knows where each was
typed: compare `ArgMatches::index_of` for `restart`, `restart_strategy`, `overwrite`, `group` and
`template` with that of `program`, for those whose `value_source` is the command line. A scratch
copy that did so refused all three above, and took `tsc -- -w`, `sh -- -c …` and options before
the name, which is how the README and EXAMPLES.md write them.

`tend create api cargo run --restart never` works today and would be refused too: it's the same
guess, right this time. The other way, everything after the program being the program's, as in
`docker run`, would save that one wrong without a word, so it isn't the pick.

Land it with tests of the table's rows and of the forms that go on working.
