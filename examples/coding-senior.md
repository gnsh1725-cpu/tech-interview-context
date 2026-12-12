# Example: Coding, Google L5 — Hire vs No-Hire

**Prompt (do not reuse):** "Meetings arrive as a stream of intervals,
out of order. After each arrival, report the total busy time so far.
Intervals can overlap."

## Hire

> **[0:30] Candidate:** Before I code — can intervals be cancelled or
> only added? How large is the stream, and do I report after every
> arrival or in batches? *[Framing: surfaces the ambiguity that
> changes the design]*
>
> **[2:00] Candidate:** Add-only, unbounded stream, report each time.
> Sorting each time is O(n log n) per arrival — too slow. I'll keep
> merged intervals in a balanced tree keyed by start; each insert
> merges neighbours, and I maintain total busy time incrementally.
> Insert is O(log n + merges). *[Approach + complexity before code]*
>
> **[18:00]** *(codes, narrating; tests overlapping, nested, and
> adjacent intervals unprompted, catches her own off-by-one on
> adjacency)* *[Self-testing]*
>
> **[32:00] Interviewer:** Now meetings can be cancelled.
> **Candidate:** That breaks merge-and-forget — I lose multiplicity.
> I'd switch to a sweep-line over endpoints with counts, or an
> interval tree storing coverage count. Trade-off is memory vs
> query time; for report-after-each, counts win. *[Follow-up ladder
> rung 3 absorbed without restarting]*
>
> **[42:00] Interviewer:** Memory constrained?
> **Candidate:** Then we accept approximate totals with a bucketed
> timeline — minute granularity, fixed array. Precision for memory,
> and I'd confirm the product can tolerate it. *[Judgment, not just
> technique]*

**Debrief:** Hire L5. Framed ambiguity, complexity first, self-tested,
absorbed two follow-ups. Turning point: minute 2 — approach chosen
with justification before code.

## No-Hire (strong L4 performance)

> **[0:30] Candidate:** Okay, so I need to merge intervals. *[Codes
> immediately; no clarifying questions]* 
>
> **[9:00]** *(working merge for a static list, correct)* Complexity
> is O(n log n). *[Correct — for a different problem than asked;
> the stream was never addressed]*
>
> **[14:00] Interviewer:** Remember, intervals arrive one at a time
> and you report after each.
> **Candidate:** Oh. Then I re-run the merge each time? That's
> O(n² log n)… maybe cache the sorted list and insert in place.
> *[Needs interviewer to reframe; recovery is partial]*
>
> **[28:00]** *(insertion version works; edge cases found only when
> interviewer supplies nested intervals)* *[Testing prompted]*
>
> **[38:00] Interviewer:** Now meetings can be cancelled.
> **Candidate:** Hmm. I'd need to… store all of them and re-merge?
> *[Follow-up ladder stops at rung 1; hint needed to proceed]*

**Debrief:** No-hire L5, hire L4. Code was correct; framing and
follow-up absorption were Mid-level. Turning point: minute 14 —
the interviewer, not the candidate, owned the problem definition.

## The contrast that decides it
Both candidates can code. The L5 candidate defined the problem,
chose an approach against alternatives, and treated follow-ups as
design questions. The L4 candidate solved the problem they expected
instead of the one given. At L5, that difference is the whole round.
