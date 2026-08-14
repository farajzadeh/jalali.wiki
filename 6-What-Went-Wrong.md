# 6. What Went Wrong

Read this before trying it on anything you care about.

## The reviewer wrote into the shared directory

The one mechanical risk in the builder/reviewer arrangement, and it happened.
A shell slip — `S="$SCRATCH" && cat > file` with no `cd` — put a scratch file
in the project root.

No damage: nothing tracked was touched, no filename collided, it never entered
a commit. But it *could* have overwritten a source file, and nothing would
have stopped it.

**If the work matters, give the reviewer a worktree** (`cx wt add
jalali/review`) so it is mechanically incapable of touching the builder's
files. You lose "reviewing exactly the working tree" and gain a guarantee. For
this build the shared directory was the right call and the tripwire caught the
slip; for a repository with history worth losing, it would not be.

## Sessions stall silently, and the failure looks like success

Three ways an unattended session goes quiet, all of which look similar from
outside:

- **The trust prompt.** Never answered, so nothing is ever written; `cx peek`
  reports `fresh` indefinitely. Fixed by pre-trusting — see [Setup](1-Setup).
- **A permission prompt**, if you did not pass a permission mode. `blocked`.
- **Claude exits.** `dead` — the pane falls back to a shell.

`cx peek` distinguishes all three, which is the entire reason it exists. But
the driver has to actually look, and act differently for each. A driver that
treats everything as "nudge it again" will nudge a dead session forever.

## `cx peek <target> --json` returned every session

A real cx bug, found by this build. The human table filtered to the target;
the JSON did not. A driver taking `.sessions[0]` — the obvious thing to write
— read a completely unrelated session's transcript and believed it.

It surfaced as a probe session confidently reporting another project's
deployment as its own work. Nothing errored. Nothing looked wrong.

Fixed, with all four filter cases pinned in the integration suite. **Both
output paths share one filter now**, which is the actual lesson: a filter
implemented twice is a filter that will disagree with itself.

## Every Claude option was silently dropped

Also found here, and worse. `cx_claude_opt` was being called as:

```sh
used=$(cx_claude_opt "$1" "${2:-}")
```

A command substitution runs in a **subshell**, so the three globals that
function exists to set were discarded the instant it returned. The word count
came back correct, so argv was consumed properly and every option parsed
without complaint — while `--permission-mode`, `--model`, `--effort` and
`--dangerously-skip-permissions` reached *nothing at all*.

It had been broken since the feature was written, because the code was never
committed and so never ran through the test suite. Five tests had been failing
that whole time, unseen.

**Uncommitted work is untested work.** That is the lesson, and it cost more
than the bug did.

## A nudge can report success without submitting

The third cx bug, and the nastiest. `cx nudge` pastes into the pane and then
sends Enter. tmux delivers both immediately; the TUI drains them at its own
pace, and an Enter arriving while a large paste is still being read is
absorbed **into** the paste. The prompt then sits in the input box, complete
and unsent, while cx reports `sent`.

A driver that trusts "sent" waits forever on a session it never actually asked
anything — and the session merely looks idle.

It is a race, so it passed the first reproduction attempt. Six consecutive
40-line nudges reproduced it. The wait before Enter now scales with payload
size, and the pane is checked for a pending-paste marker with one retry.

Found by a driver mid-run, on a 30-line prompt, after dozens of shorter ones
had landed cleanly. **The driver's own handling was the right one**: it
repaired the stall with a bare Enter rather than re-nudging, which would have
concatenated a second copy onto the pending buffer.

## Agreement is not verification

The holiday data was self-consistent and wrong. The reviewer's fixture matched
the implementation — but both descended from the same source, so the match
proved nothing. Twenty-three of thirty-seven dates were wrong, and the
agreement never wavered.

Two sessions only catch this when their *evidence* is independent, not just
their reasoning. The fix was to demand published citations and to make the
type distinguish a sighting report from a calendar page. Worth designing for
from the start if correctness depends on facts neither session can derive.

Related: **`approximate: true` was doing two jobs** — "cannot be known until
observation" and "we did not check". Any flag that means both means neither.

## Two sessions can duplicate effort

Not a failure exactly, but a cost. The reviewer built a browser harness and an
ICU oracle — excellent work, and time the builder was not being driven. The
driver has to sequence them: at one point it deliberately kept the reviewer
*off* `npm test` while the builder was mid-fix.

If your DoD is small, one session is cheaper. The second session earns its
keep when correctness is hard to see from inside the code — which is exactly
where the concurrency bug was found.

## What this is bad at

**Exploratory work.** If you cannot write down what done looks like, there is
nothing to drive towards. You will get something confident and wrong, quickly.

**Anything where being wrong is expensive.** These sessions ran with
`--dangerously-skip-permissions` on a machine that could afford it. That is
not a mode to use where a mistake costs real money or real data.

**Work that needs taste more than correctness.** "A month grid that is
genuinely nice to look at" got a good result, but there is no oracle for it —
the reviewer could verify keyboard navigation and could not verify beauty. The
parts of the DoD that were checkable were checked; the rest was taken on
trust.

## What it is good at

Well-specified work with objective correctness criteria, where the middle is
mechanical. The specification is the expensive part and stays yours. Once it
exists, a driver plus two sessions will grind through it and — with a reviewer
that builds its own oracles — find things a single session would not.

The concurrency bug is the case for it. A holiday cache returned by reference,
where one handler's `.sort()` poisons every later response process-wide, found
by a session whose entire job was to disbelieve the one that wrote it.
