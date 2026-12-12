# Example: Behavioral, Amazon L6 — Hire vs No-Hire

**Question (do not reuse verbatim):** "Tell me about a time you owned
an ambiguous problem with no clear owner. Which Leadership Principles
does it show?" *(Ownership, Dive Deep, Bias for Action)*

## Hire

> **[1:00] Candidate:** Our checkout error rate spiked every Friday
> deploy, ~0.8% of orders, roughly $40k/week in failed checkouts.
> Three teams each owned a piece; nobody owned the seam. I took it.
> *[Scope + metric + personal role in the first minute]*
>
> **[4:00]** *(Dive Deep: correlated deploy markers with payment
> timeouts, found a connection-pool config that only manifested
> under Friday traffic shape; describes the two hypotheses that
> were wrong first)*
>
> **[8:00] Interviewer:** Who disagreed with your fix?
> **Candidate:** Payments team — my pool change touched their
> service. I brought the error budget math and a rollback plan;
> we shipped behind a flag on a Tuesday, not Friday. *[Disagreement
> + resolution + judgment]*
>
> **[11:00] Candidate:** Error rate went to 0.05%. The lasting fix
> was a deploy checklist item and an alert on pool saturation —
> two other teams adopted it. What I'd do differently: instrument
> the seam before the second Friday, not the fourth. *[Impact,
> multiplied, honest reflection]*

**Debrief:** Hire L6. L6 scope (cross-team seam), metrics before/after,
personal decisions separable from the team's, reflection with changed
behaviour. LPs evidenced: Ownership, Dive Deep, Earn Trust.

## No-Hire (strong L5 performance)

> **[1:00] Candidate:** We had a project where the requirements kept
> changing and nobody was sure who owned it, so we had a lot of
> meetings and eventually we shipped it. *[No metric, no personal
> role, scope unclear]*
>
> **[4:00] Interviewer:** What was your specific contribution?
> **Candidate:** I was on the team that built the API. We all worked
> on different parts. *[Probe 1: role still inseparable]*
>
> **[7:00] Interviewer:** What was the impact?
> **Candidate:** It launched on time and stakeholders were happy.
> *[Probe 2: impact without numbers]*
>
> **[10:00] Interviewer:** What was the hardest technical decision?
> **Candidate:** Probably choosing the database. We went with what
> the team knew. *[No alternatives, no trade-off, feature-sized scope]*

**Debrief:** No-hire L6, plausible L5. Nothing was wrong; nothing was
evidenced. Story scope was feature-sized, impact unquantified, and
three probes failed to separate the candidate from the team.
LPs claimed: Ownership. LPs evidenced: none at L6 scope.

## The contrast that decides it
Both stories may be equally true. The L6 candidate proved scope,
ownership, and impact with numbers and named decisions. The L5
candidate asserted them. At Amazon, unevidenced principles score
as absent principles — probe until there are numbers, and record
the probe where answers ran out.
