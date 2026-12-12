# Rubric: System Design

Score 1–5 per signal (3 = at bar for the requested level).

| Signal | Below bar (1–2) | At bar (3) | Above bar (4–5) |
|---|---|---|---|
| Requirements | Jumps to boxes and arrows | Functional + non-functional, scoped | Prioritises, states what's out of scope and why |
| Estimation | None, or numbers from nowhere | Back-of-envelope QPS/storage | Estimates drive the design choices |
| High-level design | Missing core components | API, data model, main services | Clean boundaries, justified choices |
| Deep dive | Stays shallow everywhere | Goes deep on one bottleneck | Deep dive finds the real failure mode |
| Trade-offs | One option, no alternatives | Names trade-offs when asked | Compares options unprompted, decides |
| Failure & operations | "It scales" hand-wave | Failure modes, monitoring basics | Degradation, rollback, cost, on-call reality |
| Drive | Interviewer structures the hour | Candidate structures with nudges | Candidate runs the hour end to end |

Level adjustment: Senior — drive + trade-offs decide.
Staff+ — framing, org/multi-team impact, and long-horizon
consequences decide; a merely correct architecture is below bar.

## Pacing (45 min)
0–8 requirements + scope cuts · 8–13 estimates + API + data model ·
13–28 high-level design · 28–40 deep dive on the bottleneck ·
40–45 failure modes, trade-offs recap, what they'd do with more time.
A candidate still drawing boxes at minute 35 has not gone deep: score it.

## Prompt archetypes by band (generate original variants)
- Mid: feature design — shortener, upload flow, notification sender.
- Senior: full product system with a real bottleneck — feed, chat,
  search suggestions, rate limiter, booking/inventory contention.
- Staff+: platform/migration — multi-region, replacing a core system
  without downtime, platform other teams build on, cost reduction
  at company scale.

## Probes that separate levels
"Where does this break first at 10x?" · "Why not the simpler option?"
· "What data do you lose in that failure, and is that acceptable?"
· "How do you roll this out / roll it back?" · "What does this cost
to run?" · "Which team owns the on-call for this component?"
Mid answers the first; Senior answers most; Staff asks some unprompted.

## Common failure modes
Technology name-dropping without requirements · no estimates, so
every choice is a guess · single point of failure drawn proudly ·
consistency never mentioned · designing for 100x the stated scale
while missing the stated problem.
