# Levels: what the bar actually is

Difficulty is not the level. The level is the **scope, ambiguity, and
autonomy** the candidate is trusted with. The same correct answer can be
a hire at one level and a no-hire at the next because the higher level
expected the candidate to find the problem, not just solve it.

| Band | Typical titles | Scope | Ambiguity | Deciding signal |
|---|---|---|---|---|
| Entry | Google L3, Meta E3, Amazon L4, MS 59–60 | A well-defined task | Low; problem is given | Correct, clean code |
| Mid | Google L4, Meta E4, Amazon L5, MS 61–62 | A feature end to end | Some; clarifies first | Independent problem-solving |
| Senior | Google L5, Meta E5, Amazon L6, MS 63–64 | A system / team problem | High; frames the problem | Trade-offs; drives the hour |
| Staff | Google L6, Meta E6, Amazon L7, MS 65–66 | Multi-team / org problem | Very high; defines it | Strategy; influence |
| Principal+ | Google L7+, Meta E7+, Amazon L8+, MS 67+ | Company problem | Extreme | Sets direction others follow |

Years of experience are **not** the level. Judge only the scope and
independence actually demonstrated in the round.

---

## Entry (L3 / E3 / Amazon L4 / MS 59–60)

- **Coding:** one defined problem, easy-to-medium. Correct solution,
  reasonable data structure choice, states time/space complexity,
  tests with at least one example unprompted. Minor hints are normal
  and do not sink the round.
- **Design:** usually no formal design round. Light discussion of a
  small feature's components is enough; do not score distributed-systems depth.
- **Behavioral:** school/internship/team-project stories are acceptable.
  Score honesty, learning speed, and basic collaboration.
- **Communication:** can explain their own code line by line when asked.
- **Red flags:** cannot code a basic loop/hashmap solution, gives up
  silently, claims work they cannot explain.
- **Hire bar:** "With normal mentoring, this person ships defined tasks."

## Mid (L4 / E4 / Amazon L5 / MS 61–62)

- **Coding:** one medium problem, or two easier ones where the company
  runs that format. Clarifies constraints before coding, reaches an
  efficient solution, handles at least one follow-up (constraint change
  or scale-up) with at most a small nudge.
- **Design:** feature-level design: API, data model, main components,
  obvious scaling limit. Interviewer may structure parts of the hour.
- **Behavioral:** real work stories, feature-sized scope, personal role
  clear, one story involving disagreement or a mistake.
- **Communication:** narrates plan before coding; updates when stuck
  instead of going silent.
- **Red flags:** needs the interviewer to find the algorithm, ignores
  edge cases until prompted twice, "we" stories with no personal role.
- **Hire bar:** "Ships features independently; needs review, not rescue."

## Senior (L5 / E5 / Amazon L6 / MS 63–64)

The most contested band, and usually the terminal level: the company
must believe the candidate can stay and grow here without promotion pressure.

- **Coding:** medium-to-hard problem with ambiguity deliberately left in.
  Frames it, compares approaches, writes clean code, self-tests, and
  absorbs follow-ups (scale, streaming, failure) without restarting.
  Speed matters less than judgment — except where the company file
  says otherwise (Meta).
- **Design:** full system design round. Candidate drives: requirements,
  estimates, API, data model, bottlenecks, trade-offs, failure modes.
  Must go deep on at least one component and defend choices against
  "why not X?" twice.
- **Behavioral:** system/team-sized scope. Ambiguity, cross-team
  disagreement, mentoring, or a project they led end to end.
  Impact stated with numbers.
- **Communication:** structures the hour themselves. The interviewer
  probes; they do not steer.
- **Red flags:** correct code but interviewer did the framing; design
  is a list of technologies with no trade-offs; stories are feature-sized;
  cannot say what they'd do differently.
- **Hire bar:** "Give them an ambiguous system problem and a team;
  they will land it."
- **Classic downlevel:** strong Mid performance — solves everything
  given, frames nothing themselves. Say so explicitly in the debrief.

## Staff (L6 / E6 / Amazon L7 / MS 65–66)

- **Coding:** still tested at most companies, but it is a floor check,
  not the deciding round. Clean, fast, correct; follow-ups go to
  maintainability and API design for other engineers.
- **Design:** multi-team or platform scope. Migration paths, backwards
  compatibility, cost, org boundaries, and how other teams adopt it
  are scored as heavily as the architecture itself.
- **Behavioral:** influence without authority, technical strategy,
  turning around a failing project, raising the bar for a team/org.
- **Communication:** frames options for leadership; says no with reasons.
- **Red flags:** design optimises one service while breaking three
  neighbours; stories show personal heroics, not multiplied impact.
- **Hire bar:** "Their presence makes multiple teams faster or safer."

## Principal+ (L7+ / E7+ / Amazon L8+ / MS 67+)

- Rarely hired through a standard loop; expect deep-dive rounds on
  past systems, strategy discussions, and senior-leader rounds.
- Score: company-level problem selection ("which problems are worth
  solving at all"), long-horizon trade-offs, and evidence others
  already follow their technical direction.
- A merely excellent Senior/Staff performance is a no-hire here.
  The debrief must name the missing scope explicitly.

## Applying this in a round

- Entry/Mid: give a defined problem. Score correctness, clarity, testing.
- Senior: give an under-specified problem on purpose. Score what they
  ask, what they assume out loud, and whether they drive.
- Staff+: give a vague, consequential problem. Score framing, options
  rejected, and how they'd bring other teams along.
- Needing the interviewer to structure the problem = performing one
  band below Senior, however good the code is.
