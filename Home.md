# Building this project autonomously with cx

This repository is a Persian (Jalali) calendar — an API and a web UI. It is
also the worked example for something else: **it was built by two Claude Code
sessions that nobody was watching**, driven towards a written definition of
done by a third.

These pages are the walkthrough. Every command here is one that actually ran,
and every number comes from the real build.

## What happened, in one paragraph

A goal was written down — a paragraph of prose saying what "done" meant. Two
sessions were started on one server: a **builder** that writes code and a
**reviewer** that reads it, runs it, and reports. Neither had a human at the
keyboard. A **driver** agent polled them every couple of minutes, judged what
it saw against the definition of done, and sent whichever one was idle its
next instruction. Seven commits later there was a working application.

## What it cost, and what it caught

| | |
|---|---|
| Elapsed | about two hours |
| Driver passes | ~20 |
| Nudges sent | 16 |
| Commits produced | 7 |
| Human interventions | 2, both when a tripwire fired |
| Real bugs the reviewer found | 3, one of them a live concurrency bug |

The interesting number is the last one. The reviewer caught a holiday cache
being handed out **by reference** — one handler calling `.sort()` on it would
have poisoned every later response, process-wide, for the life of the server.
That is not a bug a test suite written by the same session that wrote the code
tends to find. It is the reason there are two sessions rather than one.

## The shape of it

```
        ┌──────────────────────────────────────────┐
        │  cx goal — the definition of done        │
        └────────────────┬─────────────────────────┘
                         │  read every pass
                ┌────────▼────────┐
                │   cx-driver     │   judges, decides, never writes code
                └───┬─────────┬───┘
             nudge  │         │  nudge
        ┌───────────▼──┐   ┌──▼──────────────┐
        │ jalali@build │   │ jalali@review   │
        │ writes code  │   │ reads, runs,    │
        │              │   │ reports         │
        └───────┬──────┘   └────────┬────────┘
                └────── same files ─┘
```

The division that makes it work: **cx moves facts and text; it never judges.**
It will tell you a session's last turn ended, or that it has gone quiet
mid-tool-call. It will not tell you whether the work is done. That is the
driver's job, and keeping it there is what makes the whole thing debuggable.

Built with [**cx**](https://github.com/farajzadeh/cx) — a tool for running
Claude Code on servers over SSH. Its
[wiki](https://github.com/farajzadeh/cx/wiki) has the general playbook; these
pages are one build in detail.

## Start here

1. **[Setup](1-Setup)** — installing cx, provisioning a server, and the one
   step everybody misses
2. **[The Definition of Done](2-The-Definition-of-Done)** — the single input
   that determines whether this works at all
3. **[Unattended Sessions](3-Unattended-Sessions)** — starting Claude where
   nobody can answer its questions
4. **[The Driver](4-The-Driver)** — the loop, and why cx deliberately has none
5. **[This Build, Step by Step](5-This-Build-Step-by-Step)** — the real log
6. **[What Went Wrong](6-What-Went-Wrong)** — the honest part

## Should you do this?

Sometimes. It suits work that is **well-specified, verifiable, and boring in
the middle** — the specification is the hard part, and once it exists a lot of
the typing is mechanical. A calendar with an API is close to ideal: the
correctness criteria are objective, and you can check them from outside.

It suits exploratory work badly. If you cannot write down what done looks
like, a driver has nothing to drive towards, and you will get something
confident and wrong.

See [What Went Wrong](6-What-Went-Wrong) before you try it on anything you
care about.
