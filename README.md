# SoonPatch — internal testing MCP

Prebuilt binaries + one-line installer for the SoonPatch resolve MCP. The source
lives in a private repo; only the binary is published here.

## Install (macOS or Linux)

```sh
curl -fsSL https://github.com/lucasuracosta/soonpatch-dist/releases/latest/download/install-mcp.sh | sh
```

This verifies a sha256, drops the binary in `~/.soonpatch/bin`, installs the
`soonpatch` skill, and adds a one-line directive to `~/.claude/CLAUDE.md`. Then:

```sh
claude mcp add --scope user soonpatch -- ~/.soonpatch/bin/soonpatch-mcp
```

Restart Claude Code and paste a Slack permalink: `resolve this: <link>`.

See the tester runbook for details. Logs: `~/.soonpatch/mcp.log`.
