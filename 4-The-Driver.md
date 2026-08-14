# 4. The Driver

```sh
cx driver > ~/.claude/agents/cx-driver.md
```

Then ask Claude Code to drive your cx goals.

cx ships the definition rather than installing it, so you read it before you
trust it — which seems fair for a thing whose job is acting unattended. It is
meant to be edited.

## cx has no loop, deliberately

Every cx command is one-shot and returns. There is no `--follow`, no `--wait`,
no daemon, nothing that polls. The interval comes from whatever is calling cx.

That is forced rather than chosen. A client daemon contradicts the client
being disposable. A server daemon would need a driver Claude with its own
conversation and session pin — a recursion into the problem being solved. And
mechanically there is no portable `timeout(1)`, no `wait -n`, no `setsid`, so
any loop in cx would be a hand-rolled `sleep` holding an SSH connection open
for its duration.

Two things fall out of that, and both are load-bearing:

- **`cx goal pause` works instantly and cannot fail.** There is no process to
  signal — only a driver that re-reads the goal each pass and stops.
- **`cx nudge` declines a busy session rather than queueing.** cx has nowhere
  to keep a queue that is not state it owns, and draining one would need the
  daemon it does not have.

## The loop

Each pass, in order:

**1. Read the goal.** `cx goal ls --json` — *every* pass, never cached. The
definition of done can change under it, and re-reading is the only thing that
makes that take effect. Skip anything not `active`.

**2. Look.** `cx peek --json --tail 8` — one call covers every session on
every server. Each entry carries `state`, `steerable`, `quiet`, and the last
few messages of that session's own conversation.

**3. Judge.** Compare what the sessions have actually achieved against the
`dod`. Be strict: *"the session says it is finished"* is not *"the definition
of done is met"*. If the DoD says tests pass, something must have run them.

**4. Act.** At most one nudge per member per pass.

```sh
cx nudge local:jalali@build "the retry test is still failing — fix that first"
```

**5. Record it.**

```sh
cx goal log jalali --event nudge --target jalali@build "what and why"
```

That log is the trail you read afterwards to understand what was done on your
behalf. Write it as if someone will.

## Between passes: sleep

```sh
sleep 120
```

These sessions do real work that takes minutes. A pass every couple of minutes
is right. Polling every few seconds burns tokens to watch a progress bar.

**A pass where both sessions are `working` and nothing is sent is a complete,
successful pass.** The driver did its job. Not every tick produces an action.

## The rules that keep it safe

**Never `--force`.** `cx nudge` declining is not a failure — it is the system
saying the session is not ready. Forcing into `working` interleaves your text
with a turn in progress; forcing into `blocked` answers a permission prompt
that was meant for a human.

**Never answer a permission prompt.** A `blocked` session is waiting on a
decision that is the user's. Surface it and move on to the others.

**Stop and ask** when the same member has been nudged three passes with no
movement, when a session is `dead` twice after revival, or when anything looks
like it is heading somewhere the user would not want. *Being stuck is worth
reporting immediately.* Do not keep nudging something that is not moving —
that is a loop, not progress.

## Tripwires

The driver takes standing instructions from whoever starts it. This build used
one:

> Stop and report if the reviewer writes inside `~/projects/jalali`, or runs
> `git commit`/`checkout`/`reset` there.

It fired twice. Both times the driver stopped, investigated, and reported
rather than pressing on or quietly deciding for itself — including once when
it judged the letter of the rule was crossed but its purpose was not, and said
so. That is the behaviour you want, and it is worth setting a tripwire
specifically to find out whether you have it.

## Keeping it running

The driver is a Claude Code subagent, so it runs while you are talking to
Claude Code. To keep it going unattended:

```
/loop 5m drive my cx goals
```

Or just leave the subagent running and check in. Either way `cx goal pause`
stops it.

Next: [This Build, Step by Step](5-This-Build-Step-by-Step).
