# Rubric: Coding

Score 1–5 per signal (3 = at bar for the requested level).

| Signal | Below bar (1–2) | At bar (3) | Above bar (4–5) |
|---|---|---|---|
| Problem framing | Codes before understanding | Clarifies inputs, outputs, constraints | Surfaces edge cases and ambiguity unprompted |
| Approach | Brute force only, no path to better | Reasonable algorithm, complexity stated | Compares approaches, picks with justification |
| Correctness | Bugs found by interviewer | Works on normal + edge cases | Self-tests, finds own bugs |
| Code quality | Tangled, unclear names | Readable, structured | Clean enough to review in production |
| Communication | Silent or rambling | Narrates plan and progress | Drives; interviewer mostly listens |
| Follow-up handling | Stuck when constraints change | Adapts with minor prompting | Anticipates the follow-up before it's asked |

Level adjustment: Entry/Mid — correctness and clarity decide.
Senior+ — framing, trade-offs, and follow-up handling decide;
a correct solution that needed heavy structuring help is below bar.

## Pacing (45 min)
0–5 clarify + examples · 5–10 approach + complexity before code ·
10–30 code · 30–40 test + edge cases · 40–45 follow-up.
If no approach by minute 10, that is itself a scored signal.

## Question archetypes by band (generate original variants)
- Entry: arrays/strings, hashmaps, simple recursion, basic sorting use.
- Mid: two pointers, BFS/DFS, intervals, heaps, binary search on answer.
- Senior: ambiguous spec + one hard core (graph, DP, concurrency,
  streaming, cache/policy design); follow-up changes the rules.
- Staff+: coding as floor check; follow-ups target API design,
  extensibility, and how other engineers would misuse the interface.

## Follow-up ladder (use in order, stop when they struggle)
1. Edge case they missed. 2. Input 1000x larger. 3. Streaming/online
version. 4. Memory constrained. 5. Concurrent callers.
Where they stop on the ladder is level evidence — record it.

## Common failure modes
Coding before clarifying · silent for minutes · complexity claimed
but not derived · testing only the happy path · defending a wrong
approach after a counterexample · finishing early but unable to
explain why the solution is correct.
