# 2. The Definition of Done

This is the whole input. Everything downstream is mechanical; if the driver
produces something confident and wrong, this is nearly always why.

A goal is a paragraph of prose plus the sessions working towards it. It lives
on the **server**, next to the work, because it is the one thing in cx that
cannot be derived from anything else — not from git, not from tmux, not from
the conversation.

```sh
cx goal new jalali --member jalali@build --member jalali@review <<'DOD'
...the text...
DOD
```

The text arrives on **stdin**, never as an argument. A definition of done is
prose with backticks, quotes and `$(...)` in it, and on stdin nothing on
either side of the SSH connection can mangle it.

## What made this one work

The real one is [in the repo](../blob/master/README.md); here is what mattered
about its shape.

**It named the finish line in terms someone else could check.**

> **DONE MEANS:** the API answers correctly on a manual `curl`, the UI renders
> the current month correctly, `npm test` and `npm run build` both pass, and
> the README's instructions actually work when followed.

Not "a good calendar app". Every clause is something a reviewer can execute
and get a yes or no from. When the driver asks "is this done?", it has
something to check rather than a vibe to consult.

**It named the traps.**

> Correct for leap years, and for Farvardin 1 of a leap year specifically.

> Use the `Asia/Tehran` IANA zone, never a fixed +03:30 — Iran abolished DST
> in 2022.

Both earned their place. The second is the kind of thing that produces an
app that is correct in testing and an hour wrong in production for half the
year. Sessions will not infer domain knowledge you did not give them.

**It named the house style, and pointed at an example.**

> Follow the house style of `~/projects/blog/admin`: npm (not pnpm),
> Persian-only strings with no i18n layer, and `date-fns-jalali` confined to
> one boundary module modelled on `blog/admin/src/lib/jalali.ts`.

Pointing at real code in the same tree beats describing conventions. The
builder read it and matched it.

## What to leave out

**Do not specify the implementation.** The DoD said "a month grid that is
genuinely nice to look at, not a bare table" and left the rest alone. It said
nothing about component structure. That is the part the sessions are good at.

**Do not put verification instructions in it.** The DoD says what done looks
like; how to check is the reviewer's problem, and it will invent better checks
than you will. This one built an independent conversion oracle out of ICU
(`Intl` with `en-u-ca-persian`) specifically so it was not checking
`date-fns-jalali` against itself. Nobody asked it to.

## Changing your mind

Expected, and non-destructive:

```sh
cx goal dod jalali <<'EOF'
...the new text...
EOF
```

The old text is kept in `revisions`. Afterwards the only way to know what a
session was *actually* asked for at the time is to have kept it — so cx does.

## Pausing

```sh
cx goal pause jalali        # the driver stops on its next pass
cx goal resume jalali
```

Pausing touches nothing. No session is killed, no process is signalled —
there is none to signal. The driver re-reads the goal every pass and stops
when it is not `active`, which is why pausing cannot fail and cannot lose
work. See [The Driver](4-The-Driver).

## One goal, two sessions

```sh
cx goal new jalali --member jalali@build --member jalali@review
```

Members can live on different servers (`--member web2:api@tests`); the goal
records the string and the client resolves it. For this build both were on one
host, deliberately sharing a directory — see [Unattended
Sessions](3-Unattended-Sessions) for why, and what it costs.
