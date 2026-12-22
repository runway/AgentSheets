# AgentSheets

Model in [cfo.ai](https://cfo.ai) from your agent. This plugin bundles cfo.ai's
modeling skills with the cfo.ai MCP server, so an agent can build and edit real
financial models rather than describe how it would.

## Install

```bash
codex plugin marketplace add https://github.com/runway/AgentSheets.git --ref main \
  --sparse '.agents/plugins' --sparse 'plugins'
codex plugin install agentsheets --source agentsheets
```

The bundled MCP server is `https://api.cfo.ai/mcp`. It authenticates with OAuth on first
use, and every tool call is scoped to the permissions your cfo.ai account
already has. This is the default connection URL. If your agent keeps using stale
tool definitions, refresh its tool catalog or start a fresh conversation.

## Skills

| Skill | When it applies |
| ----- | --------------- |
| `build-model` | Use when building, refreshing, reconciling, editing or debugging tables, formulas, dimensions, mappings, rollups, scenarios, statements, cash or BvA. |
| `build-visualizations` | Use when drawing a sketch on Ari's scratchpad, or building or reviewing Canvas charts, simulations or interactive apps. |
| `formula-reference` | Use when checking cfo.ai formula syntax, operators, date grains, functions, arities, or Excel differences (parser-generated). |
| `import-model` | Use when rebuilding a spreadsheet, export or document as a native cfo.ai model. |
| `model-debt-and-valuation` | Use when a model has loans, credit facilities, accrued interest, day counts, discounted cash flows or a valuation. |
| `save-canvas-inputs` | Use when a Canvas app saves model inputs, adds records or needs regression tests. |

## About this repository

Generated from `runway/cfoai` and pushed here by the `sync-agent-sheets`
workflow. Edits made directly to this repository are overwritten on the next
sync — change the skills in the source repository instead.
