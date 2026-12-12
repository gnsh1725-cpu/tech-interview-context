# Example: System Design, Meta E5 — Hire vs No-Hire

**Prompt (do not reuse):** "Design live score updates for a sports
app: 10M concurrent viewers during a final, scores change a few
times per minute, viewers must see updates within ~2 seconds."

## Hire

> **[1:00] Candidate:** Clarifying scope: one match or many? Read-only
> for viewers? Is 2 seconds a hard SLA or a feel? What matters more,
> freshness or never showing a wrong score? *[Requirements + priority]*
>
> **[6:00] Candidate:** 10M viewers, updates ~3/min. If every client
> polls every 2s that's 5M req/s of mostly "nothing changed" — polling
> is dead. Push it is: persistent connections, fan-out tree.
> *[Estimate drives the design]*
>
> **[15:00]** *(API, data model, ingestion from score provider,
> pub/sub, connection servers, CDN for static match data; states
> what's out of scope: chat, betting, historical stats)*
>
> **[26:00] Candidate:** The bottleneck isn't bandwidth, it's
> connection count and the thundering herd when a goal happens —
> 10M clients reacting at once, plus reconnect storms if a
> connection server dies. I'd shard by match, jitter reconnects,
> and make updates idempotent with sequence numbers so a client
> can detect gaps. *[Deep dive finds the real failure mode]*
>
> **[36:00] Interviewer:** Why not just use a third-party push service?
> **Candidate:** For v1, honestly, yes — buy it. Build only when
> cost per connection or the 2s SLA forces us. Here's the threshold
> where I'd switch… *[Trade-off with a decision rule]*

**Debrief:** Hire E5. Drove the hour, estimates killed polling,
deep dive was the actual bottleneck, buy-vs-build answered with a
threshold. Turning point: minute 26.

## No-Hire (strong E4 performance)

> **[1:00] Candidate:** Okay, so we need WebSockets, a load balancer,
> Kafka, Redis, and a database. *[Technology list before requirements]*
>
> **[10:00] Interviewer:** How many requests per second are we handling?
> **Candidate:** A lot — 10M users, so we scale horizontally and
> add caching. *[No estimate; "scale horizontally" as incantation]*
>
> **[20:00]** *(boxes drawn: clients → LB → servers → Kafka → DB;
> arrows unlabelled; data model never specified)*
>
> **[30:00] Interviewer:** A goal is scored. Walk me through the
> next two seconds.
> **Candidate:** The score updates in the DB, Kafka publishes, servers
> push to clients. *[Happy path only; fan-out cost, ordering, and
> reconnect behaviour unexamined]*
>
> **[40:00] Interviewer:** What breaks first?
> **Candidate:** Probably the database. We'd shard it. *[Guessed
> bottleneck; the real one — connection fan-out — never surfaced]*

**Debrief:** No-hire E5, hire E4. Recognisable architecture, but the
interviewer supplied the structure, the numbers, and the failure
thinking. Turning point: minute 10 — no estimate meant every later
choice was a guess.

## The contrast that decides it
Same boxes on the whiteboard. The E5 candidate earned each box with
a requirement or a number and spent the deep dive on the component
that actually breaks. The E4 candidate named technologies and
waited to be steered. At E5, drive + trade-offs are the round.
