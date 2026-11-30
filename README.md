# frozen-corpus

Regression testing for systems whose output is a **judgment**.

A unit test answers *is this function right?* This answers a different question:

> **Did anything move that I did not mean to move?**

That question comes up when a system makes thousands of small judgments — a score, a
ranking, a recommendation, a refusal and the sentence explaining it — and a change
anywhere in it can quietly shift a number three screens away. You cannot assert your
way to that. You have to record what the system said, change the code, and look.

```python
from frozencorpus import Corpus, Snapshot, compare, frozen_clock, no_network, seeded

corpus = Corpus.from_rows(rows, key="id")

with no_network(), seeded(42), frozen_clock("2026-03-14T09:00:00") as now:
    snap = corpus.snapshot(lambda r: score(r, now))

drift = compare(Snapshot.load("baseline.json"), snap)
print(drift.report())        # "NO DRIFT"  or every record that moved
```

## If you grade model output, this is your problem with different nouns

The corpus is your prompt set. The judgment function is your grader — a score, a label,
and the sentence justifying it. The baseline is last week's run. Change the rubric,
change the prompt, change the model, and `compare()` hands you every item whose grade
moved, including the ones you did not intend to touch. Most of the work in evaluation is
deciding whether a movement is an improvement. This only guarantees you see all of them
first.

## Try it

```
python3 examples/run.py              # 240 tickets vs the committed baseline — NO DRIFT
python3 examples/freight/run.py      # 200 loads vs its baseline — NO DRIFT
python3 tests/test_falsifiable.py    # break every check on purpose, watch them go red
```

Both baselines are committed, so `--record` refuses to overwrite one unless you add
`--force`. That refusal is the point, not an error.

Now change a number in `examples/triage.py` — make `enterprise` weigh 2.1 instead of
2.0 — and run it again:

```
240 tickets scored against baseline.json
DRIFT — 24 changed, 0 added, 0 removed
  T-4004
     was: {'age_h': 60.01, 'breached': True, 'score': 9.0, 'why': 'Past SLA by 52.0 h. …'}
     now: {'age_h': 60.01, 'breached': True, 'score': 9.45, 'why': 'Past SLA by 52.0 h. …'}
  …
```

Twenty-four tickets moved. You changed one constant. That is the whole point.

## A freight example: will this load make its appointment?

The support-ticket demo shows the mechanics. This one is the problem the harness was
built for. `examples/freight/` is a synthetic board of 200 truckloads in transit,
checked at 2 AM: miles left, the driver's remaining hours of service, and the
delivery appointment. For each load it answers the question a night dispatcher answers
all shift: on time, at risk, or late, and the sentence explaining why. It uses the
public hours-of-service limits (11 hours driving, then a 10-hour break).

```
python3 examples/freight/run.py      # 200 loads: 121 on time, 48 at risk, 31 late. NO DRIFT
```

Now make the at-risk threshold a little more cautious (`AT_RISK_SLACK_H` from 2.0 to 3.0
hours in `examples/freight/board.py`) and run it again:

```
DRIFT — 12 changed, 0 added, 0 removed
  L-7012
     was: {'slack_h': 2.21, 'status': 'on_time', 'why': '2.2 h of cushion. Nothing to do yet.'}
     now: {'slack_h': 2.21, 'status': 'at_risk', 'why': 'Only 2.2 h of cushion with a 10-hour break in the plan. One slow stretch and it misses.'}
```

Twelve loads that a dispatcher would have ignored now show up on the at-risk list.
Whether that's the right call is a judgment about how the desk runs. The harness
makes sure you see all twelve before you ship the change, instead of finding out from
a receiver at 6 AM.

All data in the example is synthetic. No carrier's loads, drivers, or customers are in this repo.

## The four things that make a run repeatable

A harness is worthless if two runs of unchanged code disagree, so every source of
disagreement gets nailed down before the first baseline is recorded.

| | Why it drifts | What this does |
|---|---|---|
| **The clock** | Anything measuring an age or a deadline reads it. A corpus scored at 06:00 does not match one scored at 06:01. | `frozen_clock()` hands you one pinned `now` to pass down. |
| **The network** | A weather lookup, a geocode, a flag fetched at import — each makes the corpus a function of the day it ran. | `no_network()` raises on any socket, so the omission is an error instead of a slow-moving lie. |
| **The seed** | Sampling, shuffling, anything stochastic. | `seeded()` pins `random` and sets `PYTHONHASHSEED` for subprocesses. |
| **The fixture** | A corpus that changes under you is not a baseline. | Yours to freeze. Commit it. |

## What it refuses to do

This is most of the value, and it is all learned the hard way.

**It will not call two runs equal because the second one was empty.** The most common
way a regression suite dies is quiet — the fixture stops loading, every record
vanishes, nothing differs from nothing, and the suite reports OK for months.
`Corpus.from_rows([])` and `compare()` against an empty snapshot both raise.

**It will not overwrite a baseline by accident.** `save()` refuses an existing path
unless you pass `overwrite=True`. Re-baselining is a decision somebody makes and
writes down, not a side effect of running the tests. A harness that regenerates its
own baseline every run proves only that the code agrees with itself.

**It will not treat float noise as drift.** Values are compared at six decimal
places. Two Python builds can disagree in the sixteenth, and a harness that cries
wolf is one people stop reading.

**It will not swallow duplicate keys.** Real exports carry them. Snapshots are keyed
by id, so duplicates silently drop all but the last — `corpus.duplicate_keys` reports
them instead, and the count lands in the snapshot's `meta`.

## Prove it can fail

```
python3 tests/test_falsifiable.py
```

Thirteen deliberate breakages, each one checked to make sure it is caught: a changed
value, a vanished record, an empty corpus, an empty baseline, a silent overwrite, a
live socket, a duplicate key. **A regression suite nobody has watched go red is a
suite nobody should trust.**

```
breaking things on purpose:

  ok    one changed value is drift
  ok    identical runs are clean
  ok    ten vanished records is drift
  ok    empty corpus raises
  ok    empty baseline raises
  ok    1e-12 of float noise is not drift
  ok    re-baselining needs saying out loud
  ok    no_network blocks a socket
  ok    duplicate keys are reported
  ok    a later corpus does not rewrite an earlier one's duplicates
  ok    a clean corpus's snapshot carries no duplicate_keys
  ok    frozen_clock returns the pinned time
  ok    seeded() repeats

ALL CHECKS PASS — the harness fails when it should
```

## Where this came from

I run a night dispatch desk at a trucking company. On my own time I build a scoring
engine of my own — it makes tens of thousands of judgments across a board of freight:
can this truck still make that delivery, by when, and what is the honest sentence
explaining why. Every one of those is a number somebody acts on at two in the morning.

Changing one weight in my engine moves things I did not predict. I needed a way to see
what moved, so I wrote this. What is published here is that harness, generalised —
none of the engine itself, and nothing belonging to any employer.

No dependencies. Python 3.9+. MIT.
