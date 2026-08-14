# Command Reference

Only the commands relevant to autonomous builds. `cx --help` has the rest.

## Setup

```sh
cx host add                          # add a server
cx provision <host>                  # install/update the agent (idempotent)
cx login <host>                      # one-time Claude sign-in, on the server
cx doctor                            # check this machine and every server
cx new <host>:<project>              # create and register a project
```

## Goals

```sh
cx goal new <name> --member <target>... <<'EOF'   # DoD on stdin
...
EOF

cx goal ls [--state active|paused|done]
cx goal show <name> [--json]
cx goal dod <name> <<'EOF'           # replace the DoD; old text kept
cx goal member add|rm <name> <target>
cx goal pause|resume|done <name>
cx goal log <name> --event E --target T "text"
cx goal rm <name>
```

Goals live on the server. Members may name another host
(`--member web2:api@tests`); the agent stores the string, the client resolves
it.

## Sessions

```sh
cx open <target>                     # attach (creates if needed)
cx open -d <target>                  # start it, do not attach
cx open -d --permission-mode acceptEdits <target>
cx open -d --dangerously-skip-permissions <target>
cx open -d --model opus --effort high <target>
cx open <target> -- --some-claude-flag        # passed through verbatim
cx stop <target> [--all]
cx status                            # what is running, with a MODE column
```

`--permission-mode` takes `acceptEdits`, `plan`, `auto`, `manual`, `dontAsk`,
`bypassPermissions`. The mode is fixed when the pane's Claude launches and
cannot be changed on a live session — which is why `cx status` shows it.

## Watching and steering

```sh
cx peek                              # every session, every server
cx peek <target>
cx peek --json --tail 8              # the driver's read call
cx nudge <target> "what to do next"
cx nudge <target> <<'EOF'            # multi-line, via stdin
EOF
cx nudge <target> --force "..."      # override a decline
```

### States

| state | meaning | nudge? |
|---|---|---|
| `fresh` | up, conversation not started | yes |
| `working` | transcript still moving | no |
| `idle` | last turn finished | yes |
| `blocked` | mid-turn, quiet past the grace period | no — needs a human |
| `dead` | Claude exited | no — `cx open -d` to revive |
| `unknown` | nothing readable | no |

A declined nudge **exits 0** with `sent: false` and a reason. A driver in a
loop has to tell "busy, come back" apart from "this is broken".

## The driver

```sh
cx driver > ~/.claude/agents/cx-driver.md
```

Then ask Claude Code to drive your goals, or `/loop 5m drive my cx goals`.

## Settings

| variable | default | what it does |
|---|---|---|
| `CX_IDLE_GRACE` | 120 | seconds a session may be quiet mid-turn before `blocked` |
| `CX_PEEK_TAIL` | 6 | messages included in `cx peek --json` |
| `CX_GOAL_HOST` | — | which server holds goals when unspecified |
| `CX_DEFAULT_HOST` | — | host for bare project names |

In `~/.config/cx/config`.

## Exit codes

`0` ok · `1` error · `2` not found · `3` usage · `4` conflict · `5` ambiguous
· `78` config

## Things that will bite you

- **Pre-trust the directory** or an unattended session hangs forever on
  Claude's trust prompt. See [Setup](1-Setup).
- **`cx ask <target>@<label>` refuses when that session is live** (exit 4).
  Two `claude` processes on one conversation means two writers on one
  transcript and the loser's turns are lost. Use `cx nudge`.
- **`cx shell` rejects Claude options** rather than ignoring them — it starts
  no Claude.
- **A worktree is not a label.** `@label` shares the directory; `/worktree`
  does not. Two *writing* sessions want worktrees.
