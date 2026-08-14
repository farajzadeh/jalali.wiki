# 1. Setup

cx runs Claude Code on servers over SSH. The client holds no credentials and
never runs Claude locally — Claude runs on the server, signed in there once,
interactively. Everything else follows from that.

## Install and add a server

```sh
git clone https://github.com/farajzadeh/cx.git
cd cx && ./install.sh

cx host add                 # a few questions; offers to set the server up
cx provision <host>         # installs tmux, git, jq, curl and Claude Code
cx login <host>             # one-time interactive sign-in, on the server
```

For this build the "server" was the same machine, reached over SSH as `local`.
That works and is a good way to try it — nothing about cx assumes the server
is remote.

Check it:

```sh
cx doctor
```

You want `claude: installed, signed in` and an agent version of 0.3.0 or
newer. `cx peek`, `cx nudge` and `cx goal` do not exist before 0.3.0, and an
older agent will tell you to re-provision rather than failing obscurely.

## Create the project

```sh
cx new local:jalali
```

That makes `~/projects/jalali`, registers it, and runs `git init`. The server
owns the registry — the client stores nothing and can be reinstalled at any
time without losing anything.

## The step everybody misses

**Pre-trust the directory, or your unattended session will hang forever.**

The first time Claude Code runs in any directory it asks *"Do you trust the
files in this folder?"* and blocks on it. In a detached tmux session there is
nobody to answer, so it waits — silently — and never writes a transcript.
`cx peek` will report `fresh` for as long as you let it, which is technically
true and completely unhelpful.

This was hit for real during development, on the very first detached session.

The answer is recorded per absolute path in `~/.claude.json`:

```sh
python3 - <<'PY'
import json, os, tempfile, shutil
p = os.path.expanduser("~/.claude.json")
d = json.load(open(p))
key = "/home/YOU/projects/jalali"            # absolute, no ~
d.setdefault("projects", {}).setdefault(key, {})["hasTrustDialogAccepted"] = True
fd, tmp = tempfile.mkstemp(dir=os.path.dirname(p))
with os.fdopen(fd, "w") as f: json.dump(d, f)
shutil.move(tmp, p)                          # atomic; never edit in place
PY
```

Write it to a temp file and `mv` it into place. Claude Code holds
`~/.claude.json` open, and editing it in place is how you corrupt it.

Two caveats worth knowing. This is an **observed layout, not a documented
API** — if it changes, the symptom is a session stuck on `fresh`, which is
visible rather than silent. And `--dangerously-skip-permissions` does *not*
cover this: the trust prompt is separate from the permission system, and is
only skipped automatically in `-p` (headless) mode, which is not what cx runs.

## What you have now

A registered project, a server that can run Claude, and a directory Claude
will not stop to ask about. Next: [The Definition of
Done](2-The-Definition-of-Done) — which matters more than any of this.
