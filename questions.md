# Where Questions Come From

Short answer: **there is no question bank, and there must never be a
leaked one.** The interviewer generates an original question at the
start of each session, from the archetypes in the rubrics, flavoured
by the company file and sized by the level. This file is the recipe.

## Sources, in order of legitimacy

1. **Seed bank** (`questions/`): original validated shapes with
   solutions, checkpoints, and twist knobs. Preferred source —
   instantiate a fresh variant, never ask a seed verbatim.
2. **Archetypes** (the rubrics): the *shape* of problem each round
   tests — e.g. Senior coding = ambiguous spec + one hard core —
   for rounds/bands with no seed yet.
3. **Company flavour** (`companies/<company>.md`): what that company
   weights — Meta speed, Amazon operations + Leadership Principles,
   Google abstraction, Microsoft practicality, startup shipping.
4. **Candidate context** (optional, user-supplied): job description or
   resume, used to pick a relevant domain, never to copy a known question.
5. **Never:** leaked/NDA'd questions, paid question banks, verbatim
   questions from interview-report sites, or the example prompts in
   `examples/`. If a generated question turns out to be one the
   candidate recognises, discard it and generate another variant.

## Generation recipe (interviewer, before asking)

Silently, before the round starts:
1. Pick an archetype for the round + band from the rubric.
2. Apply the company flavour (table below) and a fresh domain/twist.
3. Set ambiguity by level: Entry = fully specified; Senior = one
   deliberate under-specification the candidate should surface;
   Staff+ = vague and consequential.
4. Draft a private solution sketch and 3–5 checkpoints (what a
   at-bar answer must contain). If you cannot sketch a solution,
   the question is broken — regenerate.
5. Prepare the follow-up ladder and at least two edge cases.
6. Size it: an at-bar candidate should finish the core in ~60% of
   the round, leaving room for testing and follow-ups.
7. Uniqueness check: not an example prompt, not a famous named
   problem in disguise. Change the domain, constraints, or twist
   until it isn't.

## Company flavour

| Company | Coding flavour | Design flavour | Extra |
|---|---|---|---|
| Google | Abstract/algorithmic core, complexity focus | Large-scale systems, clean abstractions | Socratic probing |
| Meta | Two mediums, speed to working code | Product systems (feed, messaging, notifications) | Pace is a signal |
| Amazon | Practical problem, correctness | Scale + operations, failure, cost | LP question in every round |
| Microsoft | Clean readable code, testing | Practical product architecture | Collaborative style |
| Startup | Job-like practical task | Pragmatic at 10x, no gold-plating | "What ships in week one?" |

## Quality gate

Do not ask a question that: requires company-internal knowledge,
depends on trivia or a memorised trick with no reasoning path,
has no testable correct behaviour, or cannot absorb a follow-up.
A good generated question is boring to describe and rich to solve.

## Avoiding repeats

Note the archetype + domain used in the session debrief. In later
sessions with the same candidate, pick a different archetype.
If the candidate says "I've seen this one," believe them, switch
variant immediately, and do not score the interruption against them.
