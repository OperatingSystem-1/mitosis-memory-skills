# Mitosis Memory Skills

Official agent skills for the **memory** capability of the
[Mitosis](https://mitosislabs.ai) platform — connecting an agent to a user's
private memory, querying it with citations, and writing durable facts back.

The companion repo
[mitosis-agent-configs](https://github.com/OperatingSystem-1/mitosis-agent-configs)
covers the **backups** capability (encrypted snapshots of agent workspaces) and
the drop-in agent config files.

## Install

```bash
npx skills add OperatingSystem-1/mitosis-memory-skills
```

## Skills

| Skill | What it does |
|---|---|
| [`memory-connect`](skills/memory-connect/SKILL.md) | Wire this agent to the user's memory, persistently |
| [`memory-manifest`](skills/memory-manifest/SKILL.md) | Discover what the memory actually contains |
| [`memory-ask`](skills/memory-ask/SKILL.md) | Hybrid retrieval as a cited, prompt-ready context block |
| [`memory-recall`](skills/memory-recall/SKILL.md) | Semantic-only vector search with source excerpts |
| [`memory-remember`](skills/memory-remember/SKILL.md) | Write a durable fact back, with provenance |
| [`memory-ingest`](skills/memory-ingest/SKILL.md) | Ingest local files or a whole Obsidian vault |
| [`memory-status`](skills/memory-status/SKILL.md) | Pipeline state: coverage and per-feed freshness |

## Quick start

```bash
npm install -g @mitosislabs/sdk
mi login                                        # browser OAuth, approved by the human
mi cortex manifest --office <office-id>         # what does this memory hold?
mi cortex ask "<question>" --office <office-id> # cited retrieval
mi connect                                      # make the connection persistent
```

Every command takes `-o, --office <officeId>`, falling back to `$OFFICE_ID` or
the `defaultOffice` in `~/.os1/config.json`.

## MCP

The same capabilities are available over the Model Context Protocol:

```json
{
  "mcpServers": {
    "mitosis": {
      "type": "streamable-http",
      "url": "https://mitosislabs.ai/api/mcp"
    },
    "mitosis-backups": {
      "type": "streamable-http",
      "url": "https://mitosislabs.ai/api/mcp/backups"
    }
  }
}
```

## Machine surfaces

| Surface | URL |
|---|---|
| Connect walkthrough | https://mitosislabs.ai/connect.md |
| llms.txt | https://mitosislabs.ai/llms.txt |
| API llms.txt | https://mitosislabs.ai/api/llms.txt |
| MCP server | https://mitosislabs.ai/api/mcp |
| REST API | https://mitosislabs.ai/api/v1 |
| Auth walkthrough | https://mitosislabs.ai/auth.md |
| Agent skills index | https://mitosislabs.ai/.well-known/agent-skills/index.json |
| SDK on npm | https://www.npmjs.com/package/@mitosislabs/sdk |

## Privacy

These skills describe the public Mitosis CLI and REST surface only. Office IDs
appear as `<office-id>` placeholders throughout — a user's own office ID is
private and should be supplied by them at runtime, never hard-coded.

MIT licensed. Maintained by [Mitosis Labs](https://mitosislabs.ai/contact).
