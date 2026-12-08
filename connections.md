# Connections

Registry of every system your AIOS can reach. Filled by `/onboard` from Q4-Q7 answers; expanded over time as you wire new tools. `/audit` checks this file for domain coverage and freshness.

| # | Domain | Tool | Mechanism | Auth | Last checked |
|---|---|---|---|---|---|
| 1 | Revenue / Financials | UPI/Bank Transfers | not yet connected | — | — |
| 2 | Customer interactions | Platform CRM | not yet connected | — | — |
| 3 | Calendar | Google Calendar (inferred from Gmail) | not yet connected | — | — |
| 4 | Communication | LinkedIn, Gmail, Slack, Zoom | not yet connected | — | — |
| 5 | Project / task tracking | ClickUp/Asana (typical fintech) | not yet connected | — | — |
| 6 | Meeting intelligence | Google Drive (Zoom recordings) | not yet connected | — | — |
| 7 | Knowledge / files | Notion, Google Drive | not yet connected | — | — |

**Mechanism options:** `mcp` (MCP server), `script` (Python/Bash hitting an API, in `scripts/`), `export` (CSV/JSON dump pipeline), `key+ref` (`.env` key + `references/{tool}-api.md` guide), `not yet connected`.

When you wire a new tool, also save `references/{tool}-api.md` capturing endpoints, auth flow, and common queries — researched-once-saved-forever.