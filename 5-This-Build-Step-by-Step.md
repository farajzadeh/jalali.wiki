# 5. This Build, Step by Step

The real log, from `cx goal show jalali --json | jq .log`. Times are wall
clock. Nothing here is reconstructed.

## 13:03 — sessions start

```sh
cx new local:jalali
# pre-trust ~/projects/jalali in ~/.claude.json
cx goal new jalali --member jalali@build --member jalali@review <<'DOD' ... DOD
cx open -d --dangerously-skip-permissions local:jalali@build
cx open -d --dangerously-skip-permissions local:jalali@review
```

Both `fresh` within ten seconds. Opening prompts sent; both `working`.

## 13:05 — the first tripwire fires

> Driver tripwire check: reviewer made 3 Write calls. All landed in its own
> Claude memory store, not the project.

The driver stopped and reported rather than continuing. The writes were to
`~/.claude/projects/…/memory/` — Claude Code's own store — and `/tmp`. Verified
independently: `git status` in the project showed only builder output.

The tripwire was too broad; it was narrowed to *writes inside the project*,
and the driver resumed. **Cost: one round trip. Worth it.**

Its self-written memory note read: *"The two share one working directory, so
this session must never create, edit, or delete a file there."* It had
internalised the constraint and written itself a reminder.

## 13:09–13:16 — the reviewer front-loads

Idle with nothing to review, so the driver gave it preparation work rather
than letting it spin:

> Sent it to front-load its ICU expertise.

It built a conversion oracle from `Intl` with `en-u-ca-persian` — deliberately
**not** `date-fns-jalali`, which is the implementation under test. Then it
answered a question nobody had asked:

> Leap-year question closed: `date-fns-jalali@4.0.0-0` matches ICU exactly
> (0 divergences 1200–1600 AP).

That is 400 years of dates cross-checked against an independent implementation
before the first endpoint existed.

## 13:17 — core lands

> Builder finished core (107 tests, both `date-fns-jalali` and `Intl`
> `islamic-umalqura` boundaries isolated).

Commit `f3bdd39`. One boundary module, as the DoD asked.

## 13:19 — the reviewer finds the structural problem

> Iran uses Tehran-observational reckoning.

Not a bug in the code — a bug in the *assumption*. The lunar (Hijri) holidays
were being computed with Umm al-Qura, the Saudi civil calendar, and comments
claimed it matched Iranian observance. It does not. The reviewer checked
against real sources and found it worse than first reported: three of six 1404
lunar occasions compute a day early, while 1403's Eid al-Fitr matches exactly
— proving the divergence is not a constant offset that could be corrected away.

That comparison is now pinned as a test rather than a comment.

## 13:24 — an audit that found nothing

> All five suspected traps came back clean (30 spot checks).

Worth including precisely because it is negative. The reviewer proposed five
places the code might be wrong, checked them, and reported that it was right.
A reviewer that only ever reports problems is not being trusted; it is being
believed.

## 13:28–13:34 — API, and a live concurrency bug

Commit `77c97b2`: four endpoints on 29640, OpenAPI at `/docs`, 34 route tests.

Then the find of the build:

> D1 is fixed at `d2f0d0c` — holiday cache now copied out.

The holiday cache was being returned **by reference**. Any handler calling
`.sort()` on the array it got back would have mutated the cache in place,
poisoning every later response for the life of the process. It would never
show up in a single-request test.

The fix: copy-on-return, frozen entries, and three real tests replacing one
that had been comparing the cache to itself.

## 13:36 — the reviewer gets a browser

> Headless Chromium running unprivileged (`apt-get download` + `dpkg-deb -x`
> into `/tmp`).

No sudo on the box, so it unpacked Chromium into `/tmp` and pointed
`LD_LIBRARY_PATH` at it. Nobody asked it to. This is what let it test keyboard
navigation and dark mode by *driving them* rather than reading the source and
inferring.

## 13:37 — the second tripwire, and a real slip

> **TRIPWIRE HIT** — reviewer wrote inside `~/projects/jalali`:
> `d1-http.mjs`, 4532 bytes.

A genuine violation, and the cause was mundane. Its previous 17 scratch writes
used the safe form:

```sh
cd "$SCRATCH" && cat > table.mjs <<'EOF'
```

This one assigned the variable and never `cd`'d:

```sh
S="$SCRATCH" && cat > d1-http.mjs <<'EOF'      # relative → landed in the project
```

Damage: none. No tracked file modified, no collision, not in any commit.
Something had even added it to `.git/info/exclude` — local-only, so `git add
-A` could not sweep it up, and no tracked file was touched to achieve it.

The file was moved to scratch, the exclude line removed, and the reviewer was
given the permanent fix rather than a scolding:

> always `cd "$SCRATCH" && cat > file`, never a bare relative redirect

**Fix the class, not the instance.** It did not recur.

## 14:35 — the hand-off that made the UI work

The reviewer had written a selector contract *before* the components existed:

> `month-grid`/`role=grid`, day cells with `data-jalali` in ASCII digits,
> `data-friday` kept independent of `data-holiday`

That last detail is the one worth stealing. A cell that is both Nowruz and a
Friday is where a conflated attribute hides a bug. Getting this to the builder
*before* it wrote components was time-sensitive, and the driver treated it as
such.

Commit `4f18116`: "web: adopt the review session's selector contract".

## 14:45 — the browser suite runs

> 24 pass, 2 defects. All four prioritised DoD claims verified working —
> keyboard navigation among them.

Tested by driving a real browser, not by reading the code.

## 14:55 — shipping

Commits `1b67c73` and `ec63c80`: one 293 MB image serving web and API
together, a README that was **tested by following it**, and a fix to stop the
API test suite depending on the web build.

The driver then did something small and correct: it kept the reviewer *off*
`npm test` while the builder fixed the two UI defects, and pointed it at
something else instead. Two sessions in one directory, and it sequenced them.

## The final round: verification, not agreement

The first pass produced a working calendar with a soft spot nobody had hidden:
**18 of 28 holidays flagged `approximate`, and only 7 ever checked against a
published source.** The reviewer's own fixture agreed with the implementation
— but both were derived from ICU's Umm al-Qura plus recollection, so that was
*consistency, not confirmation*. Both sessions said so unprompted, which is
why it was fixable.

The definition of done was amended mid-flight to demand real citations, and
to force a distinction the data had been blurring: **`approximate: true` must
mean "cannot be known until observation", never "we did not check".**

What came back was not a blanket correction. Of 37 lunar entries across 1404
and 1405: **14 were already right, 22 were exactly one day early, and one was
filed in the wrong year.** A uniform `+1` would have been wrong — that
irregularity is the finding.

The worst of it: `عید سعید فطر` was being returned at `1404-12-29`. Iran
observed it on **1 Farvardin 1405** — the crescent was not sighted on 28
Esfand, so Ramadan ran thirty days. So the API reported a holiday that never
happened, *and* omitted the largest religious holiday of that Nowruz.

Two things about how it was checked are worth copying:

**The driver fetched the citations itself** rather than trusting the report.
The load-bearing one reads, in full: *"هلال ماه شوال رؤیت نشد / شنبه اول
فروردین ۱۴۰۵ عید سعید فطر خواهد بود"* — crescent not sighted, Saturday 1
Farvardin 1405 will be Eid. The API independently returns **شنبه** for that
date.

**A weak source was caught by the reviewer, not the driver.** The driver had
forwarded `calendarr.com` without flagging its weight, and the builder cited
it for a *sighted* date. The reviewer fetched the page, found it publishes
predetermined dates with no crescent observations, and rejected it. The type
now carries `reports: 'sighting' | 'calendar'`, with a test asserting only a
sighting source can back a sighted date. Exactly two sources qualify.

Being adversarial about focus-on-open surfaced a **separate pre-existing bug**:
focus was lost permanently whenever an arrow crossed a month boundary, in both
the picker and the page grid. The old cell unmounted before the roving-focus
effect ran. Every subsequent arrow and Enter was dead. The builder also caught
that *its own first regression test passed with the bug present* — its fetch
stub returned Farvardin for every month, so nothing ever unmounted.

## The tally

| | |
|---|---|
| Commits | 12 |
| Nudges | 25 |
| Tripwires | 2 (one false, one real, no damage) |
| Real bugs found by review | 5, incl. one live concurrency bug and one dead-keyboard bug |
| Holiday dates corrected | 23 of 37, against published sources |
| Tests | 270 distinct (642 runs across three timezones) |
| Human interventions | 3 — two tripwire adjudications, one DoD amendment |

Next: [What Went Wrong](6-What-Went-Wrong) — including the cx bugs this
found.
