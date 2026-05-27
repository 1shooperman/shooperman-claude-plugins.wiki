# shooperman-claude-plugins

A custom Claude Code plugin marketplace by [Brandon Shoop](https://github.com/1shooperman).

## Quick Start

```bash
# Add the marketplace
claude plugin marketplace add https://github.com/1shooperman/shooperman-claude-plugins.git

# Install a plugin
claude plugin install pokemon-gbl

# Update or remove the marketplace
claude plugin marketplace update shooperman-claude-plugins
claude plugin marketplace remove shooperman-claude-plugins
```

## Available Plugins

### [pokemon-gbl](https://github.com/1shooperman/shooperman-claude-plugins/tree/main/plugins/pokemon-gbl)

A Claude Code plugin for Pokemon GO Battle League (GBL) — team building, type chart lookups, type matchup quizzes, and personal collection management.

| Skill | Invocation | Description |
|-------|-----------|-------------|
| `type-chart` | `/pokemon-gbl:type-chart <type1> [type2]` | GO type effectiveness for single or dual types (1.6x / 0.625x / 0.39x multipliers) |
| `quiz` | `/pokemon-gbl:quiz [n]` | Interactive type matchup quiz; optionally specify number of questions |
| `team-builder` | `/pokemon-gbl:team-builder <cup> <cp>` | Build or evaluate a GBL team for a given cup and CP cap; voiced as HomeSliceHenry; surfaces picks from your personal collection |
| `ingest-mons` | `/pokemon-gbl:ingest-mons [csv_path] [db_path]` | Load your GO collection from a CSV into the local mons.db |

**Data sources:** pvpoke.com (rankings), pokemondb.net (type chart), personal mons.db (SQLite)  
**Cache:** `~/.cache/pokemon-gbl/` (type chart + mons.db, permanent) · `skills/get-rankings/.cache/` (rankings, 48h TTL)  
**MCP server:** `mons-db` — exposes `list_mons`, `search_mons`, `get_mon`, `collection_summary` to skills

### [fitness-coach](https://github.com/1shooperman/shooperman-claude-plugins/tree/main/plugins/fitness-coach)

A Claude Code plugin that builds personalized fitness plans using a panel of real-world health and fitness experts. Coaches debate in two parallel rounds; the synthesis produces a consolidated weekly plan.

| Skill | Invocation | Description |
|-------|-----------|-------------|
| `onboard-user` | `/fitness-coach:onboard-user` | Run athlete intake and save profile to `~/.cache/fitness-coach/USER_CONTEXT.md` |
| `onboard-staff` | `/fitness-coach:onboard-staff <name1> <name2> ...` | Build a coaching panel from named real-world experts |
| `plan` | `/fitness-coach:plan <goal>` | Run the multi-coach debate and produce a consolidated training plan |

**Cache:** `~/.cache/fitness-coach/` (user context, staff personas, session plans)

### [custom-plugin-tools](https://github.com/1shooperman/shooperman-claude-plugins/tree/main/plugins/custom-plugin-tools)

A Claude Code plugin that writes PR descriptions using four parallel agents: change summarizer, security auditor, test planner, and SDET.

| Skill | Invocation | Description |
|-------|-----------|-------------|
| `update` | `/custom-plugin-tools:update [PR number]` | Build or refresh a PR description for the current branch or a specified PR number |

### [slack-publish](https://github.com/1shooperman/shooperman-claude-plugins/tree/main/plugins/slack-publish)

A Claude Code plugin that converts local Markdown files to Slack `mrkdwn` and posts them as channel messages via `chat.postMessage`. Includes a compose skill for drafting before sending.

| Skill | Invocation | Description |
|-------|-----------|-------------|
| `compose` | `/slack-publish:compose <filename> [channel]` | Draft a Markdown file in `~/.cache/slack-publish/` and optionally publish immediately |
| `publish` | `/slack-publish:publish <markdown-file> <channel>` | Convert a `.md` file to Slack mrkdwn and post to a channel |

**Prerequisites:** `SLACK_BOT_TOKEN`, bot scopes `chat:write` / `channels:read` / `groups:read`, bot invited to destination channel  
**Cache:** `~/.cache/slack-publish/` (compose drafts)

### [update-marketplace](https://github.com/1shooperman/shooperman-claude-plugins/tree/main/plugins/update-marketplace)

A Claude Code plugin that updates the marketplace and all installed plugins to the latest versions.

| Skill | Invocation | Description |
|-------|-----------|-------------|
| `update` | `/update-marketplace:update` | Update the marketplace and each installed plugin to the latest version |

## Pages

- [[Hook-Permissions]] — How the permission hook works and what it auto-approves
- [[Cache-Architecture]] — Where runtime cache data lives and why
