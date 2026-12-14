---
name: visibility-report
description: Measure answer engine optimization (AEO) for a Radarkit project. Use when the user asks for an AEO report, AI search visibility trends, brand mentions by model, or examples of answers that leave their brand out. For general questions about what AEO means, explain the concept without accessing a project.
---

Use this skill for a project AEO report or a question about brand visibility in tracked AI answers.

1. Call `list_projects`. If the account has one project, use it. If it has several and the user
   did not name one, ask which project before spending credits.
2. Work out the window. Default to the last 30 days ending today. Accept "last week", "this
   month", "since 1 August" and convert to `from` and `to` as YYYY-MM-DD. Visibility accepts up
   to 366 days in one call.
3. Call `get_visibility` with the project id and the window. Read `summary` for the overall
   score, `by_model` for one row per AI model, and `series` for the day-by-day line.
4. If the user asks why, or which answers drove the number, call `get_sentiment` for the
   sentiment split and `list_responses` with `brand_mentioned: false` to show the answers that
   left the brand out. Keep `include_content` off unless the user wants the answer text.
5. Report overall visibility and the highest and lowest mention rates among models with data.
   Compare the first and last week when both are available. Include sentiment only if retrieved.
   Name the tracked models and dates, and report how many API credits were spent.

Do not average numbers across models yourself. The `summary` field already does that. Do not describe
days that have no data as zero visibility. Say there was no run that day. Do not call the
same tool twice for the same window.
