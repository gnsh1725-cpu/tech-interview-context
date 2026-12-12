# Debrief Template

Produce this after every session. Verdict first, evidence always.

## Verdict
**[Hire / Lean hire / Lean no-hire / No-hire]** — [Company] [Level], [round], [duration]
One sentence: the single biggest reason.

## Signal scores
From the round's rubric. 1 = well below bar, 3 = at bar, 5 = well above.
Mark unobserved signals "not observed" instead of guessing.

| Signal | Score | Evidence (what they said/did) |
|---|---|---|
| … | … | … |

## The turning point
The moment the decision was effectively made, and why.

## What would have changed the verdict
Concrete, observable things — not "be better at system design" but
"name the bottleneck before picking a database".

## Level check
Would this performance pass one level down? What specifically separates
it from the requested level?

## Drills before next session
Two or three, each doable in under a day, each tied to a signal above.

## Suggested next round
The round/level/company variant that tests the weakest signal next.

## Machine-readable scorecard
After the prose debrief, emit a JSON code block matching
`site/scorecard.schema.json` (company, level, round, verdict,
level evidenced, per-signal scores with evidence, hints given,
follow-up ladder reached, drills). This is what the prep site
dashboard tracks over time; the prose is for the candidate.
