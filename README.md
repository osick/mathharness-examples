# mathharness: examples and benchmark results

What agents left behind when they worked with [mathharness](https://github.com/osick/mathharness), kept here so
that the harness's own repository stays small. Nothing in these folders was edited afterwards, except that
paths of the machine they ran on are replaced.

| Where | What |
|---|---|
| [`five-over-n/`](five-over-n) | A complete project on an open problem: for which $n$ is $5/n$ a sum of three unit fractions? Eight unattended cycles of `mh run`; 100 theorems in Lean, two dead ends and two questions on record. Install mathharness, then `cd five-over-n && mh status --all`. |
| [`benchmark-results/`](benchmark-results) | Every run of the comparison between the harness and a plain prompt, as the two sides left it: the tables (`summary.md`), each side's folder, and the reading of every statement by a referee (`reading-by-referee.md`, `reading/`). |

The comparison itself - the problems, the protocol, the scripts, and what the results do and do not show - is
described in [mathharness's benchmark folder](https://github.com/osick/mathharness/blob/main/benchmark/README.md). A smaller worked example,
`erdos-straus`, is in the [harness's repository](https://github.com/osick/mathharness/blob/main/examples/erdos-straus).

## The runs

[The log](benchmark-results/README.md) goes through them one by one: each table, what it showed, what limits it.

| Folder | What was run |
|---|---|
| `2026-11-17` | Four small problems, Claude Code with Opus 5.5 |
| `2026-11-20-pilot`, `2026-11-20-first-start` | One session per side on `five-over-n`, Fable 5.2 |
| `2026-11-20` | The first full run on `five-over-n`: eight sessions per side; with the seven errors put in by hand to test the referee (`reading/planted.md`) |
| `2026-11-21-run-2`, `2026-11-21-run-3` | The same set-up twice more |
| `2026-11-21-haiku` | The four small problems with Haiku 5.5 |

Files above 0.1 MB that are neither Markdown nor Lean, and the copies of articles a side fetched, were not kept;
each side's `not-kept.md` lists them.

MIT licence, as mathharness.
