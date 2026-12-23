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
| `build-model` | Use when building, refreshing, reconciling, editing or debugging a model's tables, formulas, dimensions, rollups or scenarios. |
| `build-visualizations` | Use when building or reviewing Canvas charts, simulations or interactive apps. |
| `formula-reference` | Use when checking cfo.ai formula syntax, operators, date grains, functions, arities, or Excel differences (parser-generated). |
| `import-model` | Use when rebuilding a spreadsheet, export or document as a native cfo.ai model. |
| `map-imported-records` | Use when formulas read imported records, or when source accounts, customers or departments map to reporting groups. |
| `model-debt-and-valuation` | Use when a model has loans, credit facilities, accrued interest, day counts, discounted cash flows or a valuation. |
| `model-financial-statements` | Use when building or checking a P&L, balance sheet, cash flow statement, cash forecast, financial ratios or budget versus actuals. |
| `model-headcount-and-pay` | Use when a model has employees, hires, departures, headcount, payroll or a hiring plan. |
| `save-canvas-inputs` | Use when a Canvas app saves model inputs, adds records or needs regression tests. |

## About this repository

Generated from `runway/cfoai` and pushed here by the `sync-agent-sheets`
workflow. Edits made directly to this repository are overwritten on the next
sync — change the skills in the source repository instead.
