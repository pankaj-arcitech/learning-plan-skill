# learning-plan

A Claude skill that builds a time-boxed learning plan when you have little time and many topics. It triages topics, builds a day-by-day checklist, saves the plan as markdown, and can teach each lesson in chat.

## What it does

1. Asks for anything missing: topics, minutes per day, days, current level, and reason.
2. Ranks topics by urgency x payoff and splits them into Now, Later, and Parked.
3. Builds a daily plan where each day fits your minutes: a short lesson plus one hands-on exercise.
4. Adds spaced review, a catch-up buffer, and a weekly quiz.
5. Saves the plan to `~/learning-plans/<topic-slug>-<YYYY-MM-DD>.md`.
6. Teaches each lesson in chat (unless `--no-teach` is used).

## Usage

```
/learning-plan Lambda or ECS Fargate --mins 60 --days 1
/learning-plan Kubernetes, Terraform --mins 30 --days 14 --no-teach
```

| Flag | Default | Meaning |
|---|---|---|
| `--mins N` | 30 | Minutes per day you can really spare |
| `--days N` | 30 | Number of days in the horizon |
| `--no-teach` | off | Plan only, no lessons |

## Install

Add the marketplace, then install the plugin:

```powershell
claude plugin marketplace add pankaj-arcitech/learning-plan-skill
```

```powershell
claude plugin install learning-plan@learning-plan-skills
```

For a local copy before pushing, add the folder as the marketplace instead:

```powershell
claude plugin marketplace add ~/A-Drive/projects/Personal/learning-plan-skill
```

Restart Claude Code, then run `/learning-plan`.

## Output

- Plan file: `~/learning-plans/<topic-slug>-<YYYY-MM-DD>.md`
- Progress is tracked by ticking the day's checkbox in that file.

## Files

- `.claude-plugin/marketplace.json`: marketplace listing for the plugin.
- `plugins/learning-plan/.claude-plugin/plugin.json`: plugin manifest.
- `plugins/learning-plan/skills/learning-plan/SKILL.md`: the skill instructions Claude follows.
- `README.md`: this file.

## Notes

- Lesson facts are checked with a web search before each lesson. Verify anything that matters for production.
- Does not create calendar events or send messages unless you ask and confirm.
