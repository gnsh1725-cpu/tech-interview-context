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
