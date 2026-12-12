# Tech Interview Context

A context repo for realistic mock tech interviews with any AI assistant.

Share this repo (or paste its link) with your AI, start a voice call, and say:

> Interview me. Company: Google. Level: L5. Round: system design. 45 minutes.

The AI reads [`INTERVIEWER.md`](INTERVIEWER.md), loads the matching company
file from [`companies/`](companies/), conducts the interview in that
company's format at that level's bar, and ends with a written debrief using
[`feedback-template.md`](feedback-template.md).

No app. No signup. Plain Markdown, so it works with Muse, ChatGPT, Gemini,
or any assistant that can read a repo and hold a voice conversation.

## How to use it

1. Share this repo link with your AI assistant.
2. Start a voice call (or stay in text — voice is closer to the real thing).
3. Give four things, in any order: **company, level, round, duration**.
   Example: "Meta, E5, coding, 45 minutes."
4. Optionally paste a job description or your resume for targeting.
   Do not commit personal data to a public fork — `sessions/` is gitignored.
5. Answer out loud. Think aloud; the interviewer scores what it can hear.
6. Say "end interview" (or let time run out) to get the debrief:
   hire / no-hire for that level, signal scores with evidence, the moment
   the decision turned, and drills for next time.

## What's inside

| Path | What it is |
|---|---|
| `INTERVIEWER.md` | The master protocol every AI must follow |
| `companies/` | One file per company: loop, rounds, levels, signals, quirks |
| `levels.md` | What each level actually demands (scope, ambiguity, autonomy) |
| `rubrics/` | Scoring rubrics: coding, system design, behavioral, project deep dive, practical/debugging — each with pacing, question archetypes by level, and a follow-up ladder |
| `feedback-template.md` | The debrief format |
| `examples/` | Hire vs no-hire transcripts, same prompt, annotated — calibration for the interviewer |
| `questions.md` + `questions/` | Seed question bank: original validated shapes with solutions and twist knobs — instantiated fresh each session, never leaked or asked verbatim |
| `sessions/` | Your local session notes (gitignored) |

## Companies covered

Google · Meta · Amazon · Microsoft · Generic startup

More via [`companies/_template.md`](companies/_template.md) — see
[`CONTRIBUTING.md`](CONTRIBUTING.md).

## Rules of the repo

- **Original questions only.** No leaked or memorized interview questions.
  The interviewer generates a fresh variant each session and probes with
  follow-ups, so a rehearsed answer doesn't survive.
- **Public information only.** Formats and rubrics are built from what
  companies publish about their own process, not insider material.
- **The bar is the level.** A strong L4 answer can be a no-hire L5 answer.
  Feedback always judges against the level you asked for.
