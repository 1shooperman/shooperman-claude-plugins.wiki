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

A Claude Code plugin for Pokemon GO Battle League (GBL) — team building, type chart lookups, and type matchup quizzes.

| Skill | Invocation | Description |
|-------|-----------|-------------|
| `type-chart` | `/pokemon-gbl:type-chart <type1> [type2]` | GO type effectiveness for single or dual types (1.6x / 0.625x / 0.39x multipliers) |
| `quiz` | `/pokemon-gbl:quiz [n]` | Interactive type matchup quiz; optionally specify number of questions |
| `team-builder` | `/pokemon-gbl:team-builder <cup> <cp>` | Build or evaluate a GBL team for a given cup and CP cap |

**Data sources:** pvpoke.com (rankings), pokemondb.net (type chart)  
**Cache:** `~/.cache/pokemon-gbl/` (type chart, permanent) · `skills/get-rankings/.cache/` (rankings, 48h TTL)

## Pages

- [[Hook-Permissions]] — How the permission hook works and what it auto-approves
- [[Cache-Architecture]] — Where runtime cache data lives and why
