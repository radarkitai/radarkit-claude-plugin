# Radarkit for Claude

Use Claude to track answer engine optimization (AEO) with your Radarkit data. See how often AI answers mention your brand, which competitors rank ahead of you and which pages the answers cite.

## Get started

1. Enable the plugin in Claude and connect Radarkit. You need a Radarkit account with an active plan and access to a project.
2. Sign in with Radarkit and choose your permissions. Start with **Read** for reporting. **Write** allows project changes and exports. **Agents** allows work on drafts and selected sheet rows.
3. Ask Claude to list your Radarkit projects, then choose a project for your first report.

## Try a question

- How did my brand's AI visibility change over the past two weeks? Compare each model.
- Which competitors appear in answers that leave us out? Show me the cited pages.
- What should we work on this week? Show the evidence before making changes.
- Which long Google and Bing searches show our site but aren't tracked yet? Suggest 10 prompts.
- Find 5 sites AI cites that don't mention us and draft an outreach email for each. Tell me the cost first.

## Included skills

| Skill | What it helps you do |
| --- | --- |
| [Project setup](skills/set-up-project/SKILL.md) | Find missing connections and setup steps. |
| [Visibility report](skills/visibility-report/SKILL.md) | Compare mentions and sentiment by model. |
| [Share of voice](skills/competitor-share-of-voice/SKILL.md) | Compare rankings and citations. |
| [Competitor tracking](skills/competitor-tracking/SKILL.md) | Review suggested competitors and track selected websites. |
| [Weekly review](skills/weekly-routine/SKILL.md) | Prioritize recommendations using project evidence. |
| [Prompt management](skills/manage-prompts/SKILL.md) | Choose prompts from real searches, organize them and rerun them. |
| [Outreach and Reddit](skills/outreach-and-reddit/SKILL.md) | Find sites and threads AI cites, get a contact and draft the email or reply. |
| [Site and search](skills/site-and-search/SKILL.md) | Check audits, crawler activity and search performance. |
| [Content editing](skills/edit-content/SKILL.md) | Review drafts and update your Brand Kit. |
| [Actions and sheets](skills/actions-and-sheets/SKILL.md) | Review tasks and run selected agent rows. |
| [Answer exports](skills/export-answers/SKILL.md) | Estimate the row count before creating a CSV or NDJSON file. |

## Data and permissions

The plugin contains Markdown instructions and a remote MCP connection. It installs no local executable, hook or background service.

When Claude calls a tool, it sends the authorized request to `https://api.radarkit.ai/mcp`. Depending on the task, tool arguments can include project IDs, dates, filters, prompts, URLs, competitor domains, draft text, Brand Kit fields or selected sheet rows and contact details. Radarkit returns the requested results to Claude, which can include private project data and temporary download links. Keep those links private.

Rerunning prompts sends the questions to the project's selected AI providers. Content and research tasks may access public websites. The plugin cannot send outreach emails or publish articles.

The skills tell Claude to do simple changes you ask for right away. Claude asks once, with the most it may spend, before it uses content, optimizer, action or report credits or export rows, or replaces your text. Claude may also ask you to allow a tool. You choose that under the Radarkit connector's **Tool permissions**.

Radarkit records API usage. Requests may consume project credits or export rows. Review [usage](https://radarkit.ai/settings/api/usage) or [disconnect Claude](https://radarkit.ai/settings/api/keys) at any time.

## AI models used

Radarkit writes articles, outreach emails and Reddit replies with Google's Gemini models. Tracked prompts are answered by ChatGPT (OpenAI), Gemini, AI Overviews and AI Mode (Google), Perplexity (Perplexity AI) and Copilot (Microsoft).

## Outreach contact data

The Outreach Agent finds a business contact email address for websites that AI assistants cite, so you can review a pitch before you contact them.

- **Where the data comes from:** The Radarkit agent visits each site's public pages, such as its homepage, contact and about pages, and other public web pages about that site.
- **Legal basis:** We process business contact details under legitimate interests (GDPR Article 6(1)(f)), for relevant business-to-business outreach.
- **Removal:** If your details were found and you want them removed, write to us through our [contact page](https://radarkit.ai/contact) with the subject "Remove my contact data". We will delete them from Radarkit.

[Setup guide](https://radarkit.ai/docs/mcp/setup) · [Tool costs](https://radarkit.ai/docs/mcp/tools) · [Privacy](https://radarkit.ai/privacy) · [Terms](https://radarkit.ai/terms) · [Support](https://radarkit.ai/contact)
