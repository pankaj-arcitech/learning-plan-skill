---
name: learning-plan
description: Build a time-boxed learning plan when you have little time and many topics. Triages topics by urgency and payoff, builds a day-by-day plan, saves it as markdown, and optionally teaches each lesson in chat.
---

# /learning-plan

Usage: `/learning-plan <topics> [--mins N] [--days N] [--no-teach]`

Defaults: `--mins 30`, `--days 30`. Never assume more time than the user states.

## 1. Gather inputs

Ask only for what is missing, in ONE short message:
- **Topics**: everything the user wants to learn.
- **Minutes per day** they can really spare (default 30).
- **Horizon in days** (default 30).
- **Current level** per topic: none / some / comfortable.
- **Why** (work need, project, curiosity). This sets priority.

If all of this is given, skip to step 2.

## 2. Triage

Total budget = minutes/day x days. Be honest about it.

1. Score each topic 1-5 on **urgency** and **payoff**.
2. Rank by urgency x payoff.
3. Split into **Now** (most of the budget), **Later** (lighter, after Now), and **Drop or park** (say plainly if the budget cannot cover it; do not cram).
4. Allocate roughly 60% to the top topic(s), 30% to the next, 10% to review.

## 3. Plan rules

- **80/20 content**: teach the 20% that gives 80% of practical use first.
- **Small daily units**: every day fits the user's minutes. Format: what to learn (10-15 min) + one hands-on exercise.
- **Practice beats reading**: each day ends with something the user produces.
- **Interleave** topics across days.
- **Spaced review**: every 3rd or 4th day is a 10-minute recap; each week ends with a 5-question self-quiz.
- **Buffer**: one catch-up day per week.
- **Resources**: official docs and free material first. Never invent links.
- **Milestones**: each week ends with something concrete the user can now do.

## 4. Output in chat

1. **Summary**: topics, ranking with one-line reasons, total hours, what is parked.
2. **Plan**, each day as a checkbox: `- [ ] Day N (25 min) - Topic: task. Exercise: ...`
3. **Quiz** questions, with answers under "Answers" at the end.
4. **Rules of thumb** (three lines max).

## 5. Save

Save the full plan to `~/learning-plans/<topic-slug>-<YYYY-MM-DD>.md`. Create the folder if missing. Report the full path. If saving fails, show the plan in chat and say why.

Do not create calendar events or send anything unless the user asks, and confirm first.

## 6. Teach mode (default on)

After saving, teach each day's topic in chat, 2-4 short lessons per day (about 5-8 minutes each). End the plan with: "Reply **next** to start Lesson 1."

Before each lesson, verify facts, commands and versions with a web search (official docs first). Do not teach from memory where details change. If unsure, say so.

### Lesson format

1. **Title** and `Lesson X of Y | Day N | ~Z min`
2. **Why it matters** (2 lines, tied to the user's goal)
3. **The idea in plain words** (analogy first, then the definition)
4. **Diagram** (Mermaid or ASCII)
5. **Table** comparing items, or commands with what each does
6. **Key points** (3-6 bullets)
7. **Example** with expected output
8. **Try it** (2-5 min)
9. **Check yourself** (1-2 questions with short model answers)
10. **Next**: `Reply next to continue | simpler | deeper | repeat | quiz | back`

### Control words

- `next`: next lesson
- `simpler`: easier analogy, fewer terms
- `deeper`: internals, edge cases, gotchas
- `repeat` / `back`: redo or return
- `quiz`: 3-5 questions on the last lesson; answers after the reply
- `skip`: move on and note it as skipped
- `plan`: show the plan with progress
- `stop`: end teach mode

### Progress

- Track `Progress: Lesson X of Y done` in each reply.
- When a day's lessons finish, tick that day's checkbox in the saved file (edit only that line).
- After the last lesson: a recap table (topic | takeaway), a full quiz, then offer to re-plan or add a topic.

## Flags

- `--no-teach`: produce the plan only; skip step 6.
