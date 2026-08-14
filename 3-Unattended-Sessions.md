# 3. Unattended Sessions

Two sessions, one goal, nobody watching either.

```sh
cx open -d --dangerously-skip-permissions local:jalali@build
cx open -d --dangerously-skip-permissions local:jalali@review
```

`-d` starts the session and returns instead of handing over your terminal.
That is the whole difference from a normal `cx open`; the session is created,
Claude is launched, and cx comes back.

## Why the permission flag is not optional here

A Claude session in default mode stops and asks before its first file write.
Detached, that means it hangs — forever, invisibly. There is no one at that
pane.

So an unattended session needs a permission mode that does not stop. cx
offers the whole range:

```sh
cx open -d --permission-mode acceptEdits local:api    # writes freely, still asks for risky bash
cx open -d --permission-mode plan        local:api    # plans, changes nothing
cx open -d --dangerously-skip-permissions local:api   # asks nothing at all
```

**`--dangerously-skip-permissions` means what it says.** That session can run
any command on that machine with no prompt. It is the right choice on a server
you can afford to have broken, and the wrong choice on anything else.
`acceptEdits` is the one to reach for first: it removes the stall on file
writes, which is the actual blocker, while still pausing for commands that
could do real damage.

cx says so at launch, and says it louder when detached:

```
cx: Starting local:jalali@build with ALL permission checks bypassed.
  Claude will edit files and run commands without asking.
  Only sensible on a server you can afford to have broken.
  Detached, so no one will see it ask — because it will not ask.
```

The mode is recorded per session, because a live session's permission mode
cannot be changed and is invisible from inside it. `cx status` has a MODE
column for exactly this reason — it is the only place you can find out.

## Builder and reviewer: labels, not worktrees

```
jalali@build     writes code
jalali@review    reads it, runs it, reports
```

Both `@labels` on one project, so **the same directory, the same files**, each
with its own pinned conversation. That is what `@label` is for. A reviewer
looking at a different checkout would be reviewing different code.

The alternative — `cx wt add jalali/reviewer` — gives each its own branch and
directory, which is right when two sessions are *both writing* and would
collide. It is wrong here.

**The cost is real: both sessions *can* write to that directory.** Nothing
mechanical stops the reviewer editing the builder's work. The roles are
enforced in their opening prompts:

> You READ, RUN and REPORT. You must NEVER create, edit or delete a file in
> that project, and never `git commit`. You share a directory with the
> builder, so any write from you can silently destroy their work.

That is a prompt-level guarantee, not a mechanical one, and during this build
**it was crossed** — see [What Went Wrong](6-What-Went-Wrong). Watch it,
especially early.

## The opening prompts do a lot of work

Each session gets one nudge that establishes what it is:

```sh
cx nudge local:jalali@build <<'EOF'
You are the BUILDER for a project at ~/projects/jalali. You have a partner
session (jalali@review) that reviews and tests your work but never edits —
all writing is yours.
...the full spec...
Start now: read the house style, scaffold the project, and get the API's
conversion core plus its tests working first. Work in reasonably sized chunks
and finish each turn at a natural stopping point so your progress is visible.
EOF
```

That last sentence matters more than it looks. A session that works for forty
minutes without finishing a turn is a session the driver cannot help, because
`cx peek` will show `working` the entire time and a nudge would interleave
with work in progress. Asking for natural stopping points is what makes the
loop able to run at all.

For the reviewer, the useful move was giving it something to do *before*
there was code:

> Nothing exists yet — the builder is starting now. For this first turn: read
> `~/projects/blog/admin` to learn the house conventions, then report what you
> will hold the builder to.

It came back with a conventions checklist, and later with an ICU-based
conversion oracle it had built unprompted.

## Checking on them

```sh
cx peek local:jalali
```

```
HOST   SESSION        STATE    WHO  QUIET
local  jalali@build   working  —    29s
local  jalali@review  idle     —    2m
```

| state | meaning |
|---|---|
| `fresh` | up, but this conversation has not started yet |
| `working` | the transcript is still moving |
| `idle` | last turn finished — waiting for input |
| `blocked` | mid-turn and quiet past `CX_IDLE_GRACE` (120s) — usually a prompt only you can answer |
| `dead` | Claude exited; the pane is back at a shell |

`idle` is tested before `working` on purpose: a turn that ended two seconds
ago is idle, not busy. The transcript is fresh precisely *because* Claude
stopped, and that is exactly the moment a driver wants to act.

Next: [The Driver](4-The-Driver).
