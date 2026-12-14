---
name: competitor-share-of-voice
description: Compare share of voice, rankings and citations in AI answers tracked by Radarkit. Use when the user asks which competitors outrank their brand, which websites AI models cite, or where competitors appear instead.
---

Use this skill when the user asks about competitors, share of voice, citations, sources, or rankings in AI answers.

1. Call `list_projects` and pick the project (ask if there are several and none was named).
2. Default the window to the last 30 days. Keep each source query within 31 days.
3. For competitors, call `get_competitors`. It returns the brand's own share and every
   competitor's share of mentions with an average position.
4. For the websites AI answers rely on, call `top_source_domains`. Set `cited: true` to rank by inline
   citations. Keep consulted sources separate from cited sources.
5. For a specific competitor or domain, call `list_rankings` with `domain` to see the exact
   answers and positions, or `list_sources` with `domain` for the exact pages.
6. Report the brand's share first, then the top five competitors with their share, then the
   top five source domains with citation counts. Point out the biggest gap and one concrete
   opportunity, such as a frequently cited site to investigate.

Do not present share of voice as a percentage of all AI traffic. It is the share of mentions
inside the answers this project tracks. Do not merge domains that differ only by subdomain.
Do not page through more than two pages of rows without asking. For bulk analysis use
the export-answers skill.
