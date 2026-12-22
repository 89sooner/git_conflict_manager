# CLAUDE.md

@AGENTS.md

## Claude Code specific rules

- Use `AGENTS.md` as the shared repository policy, then apply the Claude-specific command policy below.
- Prefer `rg` over `grep` for text search.
- Prefer `fd` or `fdfind` over `find` for file discovery.
- Prefer `jq` for JSON inspection.
- Prefer `git grep` when searching tracked files only.
- Prefer `sed`, `head`, and `tail` over broad `cat`.
- Prefer non-interactive commands when possible.
- Prefer machine-readable output such as JSON when available.
- Keep shell output narrow. Read the smallest relevant scope first, then expand only if needed.
- Search the smallest relevant package or directory first before scanning the whole repository. Prefer filename-only or count searches before opening many files.
- If `rg`, `fd` or `fdfind`, or `jq` is missing, use the narrowest compatible fallback and tell the user which package to install.

## Installing missing tools

These commands change the system, so run them only when the user asks.

Debian or Ubuntu:

- `apt-get update && apt-get install -y ripgrep fd-find jq`

If `fd` is installed as `fdfind`:

- `alias fd=fdfind`

macOS with Homebrew:

- `brew install ripgrep fd jq`
