# Mock Interview Prep Site (concept)

A site where users connect **their own Muse** and prepare for interviews.
The site does not run an AI interviewer. The user's Muse does — with
their memory, their calendar, their resume, and voice. The site provides
structure the chat alone cannot: a loop plan, a dashboard, and progress
over time.

## Why BYO-Muse

- **Zero inference cost** for the site; the user's Muse does the work.
- **Personal by default:** Muse already knows their background, target
  date, and past sessions; it can remind, reschedule, and drill.
- **Private:** transcripts and resumes stay with the user's Muse.
  The site only receives the structured scorecard the user approves.
- **Accountability:** Muse is proactive — a website tab is not.
  "Your Meta E5 design round is tomorrow, weakest signal is trade-offs"
  is a message Muse can send; a dashboard cannot.

## How a session flows

1. **Configure on the site:** company, level, round, duration, target
   interview date, optional job description.
2. **Session pack:** the site generates a pack — a prompt naming this
   repo, the company/level/round, and the scorecard schema
   (`scorecard.schema.json`). User copies it to Muse, or connects
   Muse to the site API once (API key via Muse's connector setup)
   and the pack is delivered automatically.
3. **Voice call with Muse:** Muse reads `INTERVIEWER.md`, the company
   file, the level bar, the rubric, and a seed; conducts the round
   in character; ends with the debrief.
4. **Scorecard returns:** Muse emits the debrief as prose for the user
   plus a JSON block matching `scorecard.schema.json`. With the API
   connection, Muse posts it to the site; without, the user pastes it.
5. **Dashboard:** signal scores over time, hire/no-hire trend per
   company/level, weakest signal, next drill, full-loop readiness.
   Muse reads the same data to plan the next session.

## MVP scope

- Landing + configurator (company × level × round) → session pack
  with copy-to-Muse prompt. No accounts needed for v1.
- Paste-back scorecard → local dashboard (progress, weakest signal).
- Full-loop planner: pick company + date, get the round schedule
  Muse will run and remind about.

## Later

- One-click Muse connection (site API + connector) so packs and
  scorecards move automatically.
- Shared code editor / whiteboard the site hosts and Muse observes.
- Committee mode: after a full loop, Muse delivers the hiring
  committee verdict across all rounds.
- Company packs and tracks (EM, PM, ML) as content, contributed
  like the repo.

## The crux

The interview itself is a commodity — any AI can ask questions.
The product is the **loop**: calibration to a company/level bar,
longitudinal signal tracking, drills between sessions, and a Muse
that holds the user to the plan. Build that; rent the conversation.
