# LearnWithAI — Broad Plan

**Theme:** bring your own agent, take a course with it.
The site owns structure and progress. The user's agent (Muse or any
capable assistant) owns teaching, examining, and coaching — by voice
or chat, with the user's memory and context. Course content lives as
open, machine-readable packs (this repo is the first one).

## The core loop

```
Chapter: learn a concept with your agent
   → Gate: one practice question that tests exactly that concept
   → Scored against a rubric. Pass → next chapter unlocks.
     Fail → targeted drill + a fresh variant of the gate. Retry.
   → …all chapters…
Final exams: full timed simulations (e.g. 45-min coding interview,
1–2 questions by company format) → committee-style debrief,
readiness verdict per company/level.
```

Progress is mastery, not completion: a chapter is done when the
user *demonstrates* the concept under test conditions, not when
they have read about it.

## Three agent modes (never blurred)

| Mode | Agent behaviour | Rules |
|---|---|---|
| **Teach** | Tutor: explains, examples, checks understanding, adapts to the user | Hints and answers allowed; Socratic by default |
| **Gate / Exam** | Examiner: in character, timeboxed, probes with follow-ups | No teaching, no hints unless asked (hints scored), original variant question |
| **Coach** | Debrief: verdict, evidence, weakest signal, drills, next step | Blunt, specific, plans the next session and reminds |

Blurring Teach into Gate destroys the signal; the protocol files
enforce the separation.

## Course structure (the scalable unit)

```
Course        e.g. Coding Interview, System Design, Behavioral,
              Product Architecture, Project Deep Dive, (later: AWS,
              PM, data, languages, school subjects…)
 └ Module     a themed group of chapters
    └ Chapter one concept
       ├ objectives      what "knowing this" means, observably
       ├ lesson outline  what the agent teaches, misconceptions to kill
       ├ worked example  one, annotated (never the gate question)
       ├ gate            seed question shape + twist knobs + rubric
       ├ pass bar        e.g. ≥3/5 on every core signal, ≤1 hint
       └ remediation     drill + variant retry if failed
 └ Final exams  blueprints by company/level: duration, question
                count, format, pass = readiness verdict
```

A new subject is a new content pack following `course.schema.json` —
no new engine. That is the scalability: **one loop, many courses.**

## Tracks in this repo (v1)

### Coding Interview
Chapters: complexity & arrays/hashmaps → two pointers & sliding
window → stacks/queues → binary search → trees & graphs (BFS/DFS)
→ heaps & intervals → recursion & DP → code design & APIs.
Final exams: Google-style 1 question/45 min, Meta-style 2/45,
Amazon-style 1 + Leadership Principles, startup practical.

### System Design
Requirements & estimation → APIs & data modelling → caching →
queues & async → sharding & partitioning → consistency →
failure & operations → trade-off defence.
Final exams: Senior product system, Staff platform/migration.

### Behavioral
Story bank → STAR structure → scope & metrics → conflict →
failure → leadership & influence.
Final exam: full behavioral loop at target level/company values.

### Product Architecture
User & problem framing → success metrics → MVP scoping →
system architecture → build/buy & trade-offs → roadmap & risks.
Final exam: design a product end to end under time pressure.

### Project Deep Dive
Picking the project → architecture narrative → hardest problem →
failures & incidents → impact & metrics → what you'd change.
Final exam: hostile-but-fair excavation of the user's real project.

## Progression rules

- **Diagnostic first:** a short placement gate can skip chapters the
  user already masters. Nobody re-learns hashmaps for a badge.
- **Pass bar per chapter** is in the manifest; default ≥3/5 on all
  core signals and at most one hint.
- **Fail = drill + variant:** agent assigns a same-day drill for the
  weakest signal, then re-tests with a fresh variant (never the
  same question). Two fails → agent re-teaches the chapter
  differently before the next attempt.
- **Spaced review:** passed concepts reappear inside later gates
  and exams; mastery decays on the dashboard if not re-demonstrated.
- **Exams unlock** when all chapters pass (or diagnostic says ready).
  Exam verdicts are per company/level: "ready for Meta E5 coding,
  not yet Google L5 design."

## Site vs agent vs content

| Layer | Owns | Does not own |
|---|---|---|
| Site (LearnWithAI) | Catalog, enrolment, progress dashboard, unlock logic, exam blueprints, scorecard history | Teaching, inference, transcripts |
| User's agent | Teaching, examining, scoring, coaching, reminders, personalisation | The curriculum, the pass bars |
| Content packs (GitHub) | Chapters, seeds, rubrics, level/company calibration, examples | User data |

Data flow is the session-pack / scorecard loop in `../site/`:
site → pack → agent session → scorecard JSON → site dashboard.
Transcripts and resumes stay with the user's agent; the site stores
scores and progress the user approves sharing.

## Integrity, honestly

The agent is the user's own, so gates are an honour system — which
is fine, because the score's only job is to guide learning. Variant
generation plus "defend your solution" follow-ups make self-deception
hard. If credentials ever matter, that is a separate proctored
product, not this one.

## Roadmap

1. **Coding track end to end** (8 chapters + 4 exam blueprints) on
   the prototype site: configurator → session pack → scorecard →
   unlock next chapter.
2. System design + behavioral tracks; dashboard mastery view.
3. Product architecture + deep dive; committee verdict across a
   full loop.
4. One-click agent connection (site API) replacing copy-paste;
   course-pack template so anyone can publish a course.
5. New domains on the same engine.

## Beyond tech: English, communication, anything performable

The loop is subject-agnostic because gates are not only questions —
they are **scored performances**. Gate types:

| Gate type | Example | Scored on |
|---|---|---|
| Problem | Coding/system-design question | Correctness, reasoning, trade-offs |
| Speaking task | 2-minute story, opinion defence | Fluency, accuracy, vocabulary, structure, intelligibility (never accent) |
| Simulation | Mock meeting, negotiation, feedback role-play | Clarity, listening, composure, outcome |
| Presentation | Talk + Q&A | Structure, signposting, handling questions |
| Written task | Email, essay, summary | Clarity, tone, correctness |

**English Speaking** (`courses/english-speaking.json`): small talk →
past-tense storytelling → opinions → meetings → presenting →
difficult conversations. Exams: full mock meeting, presentation+Q&A,
job interview in English. Voice is the natural medium — the agent
hears hesitation, tense errors, and filler words a text quiz cannot.
Correction timing follows the modes: immediate in Teach, silent
during Gate, itemised list in Coach debrief.

**Professional Communication** (`courses/professional-communication.json`):
clarity → executive updates → storytelling with data → listening →
persuasion/negotiation → difficult feedback. Exams: leadership
review, pitch + hostile Q&A.

Same engine, further domains: other languages, public speaking,
sales calls, customer support, management, maths, science,
certifications (AWS, PMP), music theory, driving theory — anywhere
a concept can be taught, then demonstrated under scored conditions.
The catalogue is content; the product is the loop.
