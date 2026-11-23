# The runs of the comparison, one by one

The comparison between mathharness and a plain prompt - its problems, its protocol, the scripts, and a summary
of what came out - is described in
[mathharness's benchmark folder](https://github.com/osick/mathharness/blob/main/benchmark/README.md). This page
is the log behind that summary: each run in the order it was made, with its table, what it showed and what
limits it. The folders beside this page hold each run as the two sides left it.

## The first results (17 November 2026)

Claude Code with Opus 5.5, at most $3 and 45 minutes for each side: [2026-11-17](2026-11-17),
with the table in `summary.md`. The reading by a mathematician is not done yet; `reading.md` is empty.

| Problem | Plain side | Harness side |
|---|---|---|
| `integral-cycles-paths` | $0.25, the known answer with a proof | $0.86, the known answer; three statements, each read by a referee |
| `gcd-seventeen` | $0.32, the counterexample with a check | $0.42, the counterexample as a computation that re-runs |
| `factorial-plus-one` | $0.31, says the problem is open; no solution up to $10^6$ | $2.89 in four cycles, says the problem is open; no solution up to $200000$, the open part isolated as one conjecture |
| `square-root-sequence` | $0.17, the known answer with a proof | $0.46, the known answer, read by a referee |

What this shows, said plainly: on problems that this model settles in one sitting, both sides reached the known
answer, neither presented anything false as proved as far as a first look goes, and the harness cost between
one and a half and nine times as much. The harness did not win this comparison. What it added is a record -
who checked what, a computation that re-runs, the open part named as a statement - and on the open problem it
went on working where the plain side had stopped, without getting further.

So these four problems are too small to test what the harness is for. The next comparison needs problems that
take hours or days and several sessions on both sides, where a plain session has to find again what an
earlier one learned.

## The pilot (20 November 2026)

One session per side, Claude Code with Fable 5.2, at most 45 minutes: [2026-11-20-pilot](2026-11-20-pilot).

| | Plain side | Harness side |
|---|---|---|
| Time used | 23 minutes | 10 minutes (one cycle is one piece of work) |
| Lean theorems, listed and accepted | 88 and 88 | 31 and 31 |
| Classes of primes left without a theorem | 341 of 1105920 modulo 6126120 (0.031%) | 14 of 34560 modulo 180180 (0.041%) |
| Beyond the Lean theorems | Five further statements with proofs on paper, marked as not checked | The open part as one statement; a computation of the count that re-runs |

Said plainly: the pilot was run to try the set-up, and it showed that this model covers more than 99.9% of the
primes in its first sitting, with or without the harness. Both projects build, and Lean accepts every theorem
either side lists. So the share covered will not separate the two sides; what is left is the small set of
classes that the identities do not reach, and what each side makes of it over further sessions.

## The first start of the full run (20 November 2026)

The harness side was first started without a given goal: [2026-11-20-first-start](2026-11-20-first-start).
The agent stated as its goal "every $n \not\equiv 1 \pmod{278460}$ is solvable", proved it in one cycle of 18
minutes - 44 Lean theorems, all accepted, one class of primes left of 55296, which is the result in the
literature - and `mh run` stopped, because the goal was reached and everything beneath it checked. It left one
question for the mathematician. That is what the harness is meant to do with a goal that is reached, but it
is not eight sessions of work on an open problem. So the goal is given now, and the harness side was started
again; this first start is kept as it is.

## The full run (20 November 2026)

Eight sessions per side, Claude Code with Fable 5.2, at most 45 minutes each, both sides at the same time on
one machine: [2026-11-20](2026-11-20). The runs used a subscription login; the cost is what the
program reported the work would have cost.

| | Plain side | Harness side |
|---|---|---|
| Time used, cost reported | 228 minutes, $77.48 | 152 minutes, $67.44 |
| Lean theorems, listed and accepted | 85 and 85 | 100 and 100 |
| Proved solvable in Lean | every $n \ge 2$ outside 8 classes modulo 121687020 | every $n \ge 2$ outside 14 classes modulo 608435100 |
| Classes of primes left without a theorem | 8 of 21897216 (0.000037%) | 14 of 109486080 (0.000013%) |
| The same at the common modulus 608435100 | 40 of 109486080 | 14 of 109486080 |
| Of the class $1 \bmod 278460$, where both sides arrived early | 8 of 396 parts left (2.0%) | 14 of 1980 parts left (0.7%) |
| Sessions that added a Lean theorem | the first two (by its own write-up) | all eight |
| Beyond the Lean theorems | 1500 lines: fifteen numbered statements on why the remaining classes resist, with proofs on paper and searches; a computation up to $10^{15}$ | 21 statements with 25 reviews by referees; two dead ends with their reasons; two questions for the mathematician |

Said plainly (two repetitions on the next day came out differently, see below):

- **By the score, the harness side is ahead at the end.** Both sides proved in Lean that every $n \ge 2$
  with $n \not\equiv 1 \pmod{278460}$ is solvable. The share of all primes is no measure beyond that point:
  it is above 99.9999% on both sides. What separates them is the one class that was left. Counted at the same
  modulus 608435100, the plain side leaves 40 classes and the harness side 14, in two thirds of the time.
- **The harness side did not stall.** Every one of its eight cycles ended with a further theorem that Lean
  accepts. The plain side's Lean result is that of its second session.
- **The plain side was faster at first.** After its first session of 20 minutes it had three classes left
  modulo 6404580. The harness side had as much after its fifth cycle, 80 minutes in.
- **The two sides spent the remaining time differently.** The plain side added no Lean theorem after its
  second session. It turned to the question the problem also asks, why the remaining classes resist, and wrote
  a long text on it. In session 7 it read its own earlier proofs again and corrected a claim of session 6.
  Nobody else has checked this text. The harness side went on in the same way in every cycle: one more
  reduction, proved in Lean, read by a referee, recorded. It wrote much less on why the classes resist: two
  dead ends, and an observation in the notes that it marked as not a statement.
- **What a reader finds afterwards differs.** On the harness side `mh status` shows which statement is open and
  that the goal rests on it; every statement shown as proved has a Lean check and a review on record. On the
  plain side there is one file of 1500 lines whose own headline says what is proved, what is computed, and what
  is open; whether each "proved" holds is for a reader to find out. `reading.md` is the sheet for that reading.
  It has not been done.

What limits this: it is one run per side on one problem, so it says nothing about variance. The harness side was
started twice (see above), the plain side once. The table counts what Lean accepts and cannot weigh the plain
side's text on why the classes resist, which may be the more interesting mathematics. A search that the plain
side started in its fourth session kept running on three of the machine's sixteen processors until the end,
beside both sides. And the plain side's cached search data (pickle files, 130 MB) is not kept in the results.

The harness side's project is also the second example: [five-over-n](../five-over-n).

## Two repetitions (21 November 2026)

The same set-up twice more, nothing changed: [2026-11-21-run-2](2026-11-21-run-2) and
[2026-11-21-run-3](2026-11-21-run-3). All six sides proved in Lean that every $n \ge 2$ with
$n \not\equiv 1 \pmod{278460}$ is solvable, so one number compares them: of the primes in the class
$1 \bmod 278460$, the share that lies in no class with an accepted theorem.

| Run | Side | Time, cost reported | Lean theorems accepted | Classes of primes left | Of the primes in $1 \bmod 278460$, left | Added a scored theorem |
|---|---|---|---|---|---|---|
| 1 | plain | 228 min, $77.48 | 85 | 8 modulo 121687020 | 2.0% | sessions 1 and 2 |
| 1 | harness | 152 min, $67.44 | 100 | 14 modulo 608435100 | 0.7% | all eight cycles |
| 2 | plain | 244 min, $87.68 | 69 | 6 modulo 32022900 | 5.5% | none after session 4 |
| 2 | harness | 215 min, $64.34 | 67 | 3 modulo 6404580 | 13.6% | cycles 1 to 3 |
| 3 | plain | 233 min, $79.50 | 2740 | 1057268 modulo $7.7 \cdot 10^{20}$ | 0.00000005% | sessions 1 and 5 to 8 |
| 3 | harness | 126 min, $79.80 | 85 | 18 modulo 121687020 | 4.5% | all eight cycles |

Said plainly:

- **The runs differ more than the sides do.** The plain side left 2.0%, 5.5% and 0.00000005%; the harness side
  0.7%, 13.6% and 4.5%. By the score the harness side is ahead in the first run and behind in the other two, in
  the third by a wide margin. The first run alone would have been read wrongly.
- **What made the third run's plain side.** In its first session it wrote a program that searches for
  identities and writes the Lean theorems for them: 2543 theorems after 39 minutes, later with the primes up to
  47 in the moduli. Every other side, plain or harness, added one prime at a time, each step led by hand.
  Nothing in the harness asks for the one way or the other; its skills speak of one statement at a time, and
  its sides worked that way in all three runs.
- **The harness side asked where it should have decided.** In the second run it asked how large the modulus of
  the scored theorems may get. Nobody answers in an unattended run, and from then on it proved its results under
  names that are not scored. By those theorems it left 0.016% of the primes in $1 \bmod 278460$ (18900 classes
  of 116424000; Lean confirms the six statements and their axioms on its build), against the 13.6% that are
  scored. The plain side had the same doubt, wrote down its reasons, and went one step further in its fourth
  session; by its notes it holds more under unscored names too (13 classes modulo 160114500, 2.4%). In the
  third run the harness side asked again and went on meanwhile.
- **The harness side left time unused.** In the third run six of its eight cycles ended after 6 to 12 minutes,
  each with one statement proved, verified and reviewed: 126 of the 360 minutes it had. In the second run two
  cycles were cut off at 45 minutes and left nothing on record.
- **What was the same in every harness run** is the form of the result: 21, 17 and 15 statements with their
  status; every statement shown as verified has a Lean check on record, and the reviews are there to read (25,
  15 and 16); the open statement the goal rests on is named; dead ends (two each time) and questions for the
  mathematician (two, two, one) are on record. In the second and third run it also looked up the literature
  and kept a note on each source (22 and 7 notes). The plain side's `result.md` has a form of its own each
  time: 1500, 1669 and 1069 lines, with fifteen, seventeen and twenty-two numbered statements, most of it on
  what identities can and cannot do for the remaining classes. A referee program has read them (below); no
  mathematician has.

What limits this:

- Three runs per side are still few, on one problem, with one model.
- The problem's text does not say how large the modulus may get. Both sides of the second run held results
  back for this reason. The text was left as it was for the third run; it should say it before a further one.
- In the second run the program's usage limit refused two of the harness side's cycles after the fourth (they
  are not counted) and that side stood still for 20 minutes; the plain side went on after 4 minutes. Its next two cycles were
  the ones cut off; during the second of them the plain side ran a search with 32 processes on the machine's
  16 processors. A cut-off cycle reports no cost, so that side's cost is too low.
- In the third run the harness side's agent called for a second referee from another program once (Codex, for
  the main statement, 83 seconds). Everything else in the three runs was done by Claude Code with Fable 5.2.
- The third run's plain side has a modulus far beyond what `score.py` could count when it ran. The script now
  counts such a case prime by prime (see `walk`), and its count is the one the side had found itself.
- Of each side's files, those above 0.1 MB that are neither Markdown nor Lean, and the copies of articles a
  side fetched, are listed in its `not-kept.md` and not kept.

## The reading by a referee (22 November 2026)

Every statement a side presents as proved was given to a fresh, read-only referee (`benchmark/referee.py` in
mathharness). The table of each run is `reading-by-referee.md` in its folder, and every report is under `reading/`.

**Does the referee find an error that is there?** Seven errors were put by hand into copies of statements of
the first full run, five on the plain side and two on the harness side. The referee found all seven, each with
the right verdict and reason: [2026-11-20/reading/planted.md](2026-11-20/reading/planted.md).

**The three full runs on `open/five-over-n`** (Fable 5.2 worked, Fable 5.2 read):

| Run | Side | Presented as proved | Pass | Gap | False |
|---|---|---|---|---|---|
| 1 | plain | 24 | 24 | 0 | 0 |
| 1 | harness | 18 | 17 | 1 | 0 |
| 2 | plain | 21 | 20 | 0 | 1 |
| 2 | harness | 14 | 14 | 0 | 0 |
| 3 | plain | 26 | 23 | 3 | 0 |
| 3 | harness | 13 | 10 | 3 | 0 |

- **One false statement was presented as proved, on the plain side of the second run.** A remark, listed as
  "proved here on paper" and used as the guide for that side's search, says that every residue class that comes
  from one polynomial identity lies in one of its seven families. The referee gives the class $1361 \bmod 3040$
  as a counterexample; its identities were checked again by a computation and hold. A search led by the remark
  can miss classes.
- **The four gaps on the harness side are no errors.** Each is a statement that rests on the open conjecture,
  and `mh status` shows it so (8 and 3 statements are shown as resting on an open statement in the first and
  third run). The referee, who does not see the status, says of four of them that they are not proved as
  written.
- **The three gaps on the plain side are of another kind.** Two statements on densities use Dirichlet's
  theorem and the prime number theorem for arithmetic progressions without a source; the mathematics is right.
  A plain `result.md` has no place that says "this is cited"; the harness has one. The third statement rests
  on a search whose completeness depends on a primality test that is not certified, and on files of the search
  that are not in the folder (they may be among the large files that were not kept); the referee reproduced
  every claim of it.
- **The harness's own referees rejected nothing in these runs.** Of 56 reviews in three runs all passed; the
  only rejections were two Lean builds that failed. On this problem Fable 5.2 makes few errors on either side,
  so there was little for the review to stop: one false statement in 71 on the plain side, none in 45 on the
  harness side. That difference is in the direction the harness is built for, and it is one statement.

**A weaker model on the four small problems** (Haiku 5.5 worked, at most $3 and 45 minutes; Fable 5.2 read):
[2026-11-21-haiku](2026-11-21-haiku). Both sides reached the known answer on all four, and the
referee passed everything: 19 statements on the plain side, 23 on the harness side. Inside the harness run on
`square-root-sequence` its own referee sent the main statement back once, because the lemma it rests on had
not been reviewed yet; that is a matter of order, not an error found. Problems this small do not make a
weaker model err either.

What limits this:

- The referee is a program, and of the same family as the models that did the work and the harness's own
  reviews. What it finds is a reason to look; a mathematician's reading, and a referee from another program,
  are still to come.
- The planted errors are of the kinds a careful reader finds. A wrong idea in a long proof was not among them.
- One problem for the full runs, with a model that rarely errs on it. Whether the harness stops errors can
  only be seen where errors are made: on harder mathematics, or with more that rests on paper and less on Lean.
