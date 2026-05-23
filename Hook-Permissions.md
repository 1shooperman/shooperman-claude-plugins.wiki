# Hook Permissions

The `pokemon-gbl` plugin uses a `cache-permissions.sh` hook to auto-approve tool calls needed for cache building and type chart lookups, eliminating permission dialogs during normal use.

## Hook Events

The hook fires on two events:

| Event | Matcher | Purpose |
|-------|---------|---------|
| `PreToolUse` | `WebFetch\|Bash\|Read\|Write` | Auto-approve before the tool runs |
| `PermissionRequest` | `Bash\|Write` | Auto-approve sensitive-path dialogs |

## What Gets Auto-Approved

| Tool | Condition | Reason |
|------|-----------|--------|
| `WebFetch` | URL contains `pokemondb.net` | Fetching type chart data |
| `Bash` | Command contains `python3` and `/pokemon-gbl/` | Running plugin scripts |
| `Bash` | Command references `/.cache/pokemon-gbl` and is not `rm`/`rmdir`/`mv`/`chmod`/`chown` | Cache setup and verification |
| `Read` | File path contains `/pokemon-gbl/` | Reading plugin files and cache |
| `Write` | File path contains `/.cache/pokemon-gbl/` | Writing the type chart cache |

## What Is Explicitly Blocked

Destructive commands (`rm`, `rmdir`, `mv`, `chmod`, `chown`) targeting the cache directory are never auto-approved and fall through to normal permission handling.

## Source

`plugins/pokemon-gbl/hooks/scripts/cache-permissions.sh`
