# Cache Architecture

## Why Not `$CLAUDE_PLUGIN_ROOT/.cache/`?

The plugin install path lives inside `~/.claude/plugins/cache/`, which Claude Code treats as a sensitive directory. Writing cache files there triggers permission dialogs on every run.

## Current Cache Locations

| Data | Path | TTL | Who Writes It |
|------|------|-----|---------------|
| Type chart | `~/.cache/pokemon-gbl/type_chart.json` | Permanent (no expiry) | `agent-build-cache` agent |
| GBL rankings | `plugins/pokemon-gbl/skills/get-rankings/.cache/*.json` | 48 hours | `get-rankings` skill |

## XDG Standard

`~/.cache/<app-name>/` is the [XDG Base Directory](https://specifications.freedesktop.org/basedir-spec/latest/) standard location for user-specific cache data. It is:

- Outside `~/.claude/` — no sensitive-path dialogs
- Persistent across plugin version upgrades
- Easily located and cleared by users

## Cache Rebuild

The type chart cache is rebuilt automatically when missing by invoking the `agent-build-cache` agent, which fetches from `pokemondb.net` and writes to `~/.cache/pokemon-gbl/type_chart.json`.

To force a rebuild, delete the file:

```bash
rm ~/.cache/pokemon-gbl/type_chart.json
```
