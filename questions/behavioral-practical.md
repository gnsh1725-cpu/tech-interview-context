# Behavioral & Practical Seeds

Behavioral seeds have no solution — they have an evidence checklist.
Score what the probes extract, per `../rubrics/behavioral.md`.

## B1 · Ambiguous Ownership — Senior (Amazon/Google flavour)
**Question shape:** "Tell me about a problem with no clear owner
that you took on." Probes: metric before/after, who disagreed,
what was *your* decision, what changed afterwards.
**Evidence checklist:** scope at level, numbers, personal role
separable, reflection with changed behaviour.

## B2 · Failure With Consequences — Mid/Senior
**Question shape:** "Tell me about something you shipped that
broke or missed." Probes: how you found out, who you told and
when, root cause depth, what process changed.
**Evidence checklist:** honesty speed, ownership without
self-flagellation, systemic fix not just personal resolve.

## B3 · Influence Without Authority — Staff
**Question shape:** "Tell me about changing another team's
technical direction." Probes: their incentives, your evidence,
what you conceded, whether it stuck after you left.
**Evidence checklist:** org scope, empathy for the other team,
durable adoption, credit shared.

## P1 · Duplicate Pagination Bug — Practical, Mid/Senior
**Task shape:** Candidate gets a small service (described or shared)
where paginated results occasionally repeat items while new items
are inserted. Find and fix; then handle an added requirement.
**Solution sketch:** Offset pagination over a mutating ordered set
is the bug; fix = cursor/keyset pagination on a stable sort key
(created_at + id tiebreak). Checkpoints: reproduces first,
hypothesis before fix, tests the concurrent-insert case.
**Follow-ups:** deletions during pagination; cursor tampering;
total-count requirement (and why it's expensive).
