<img src="assets/icon.png" alt="Structure" width="72" height="72">

# Structure MCP server

[Structure](https://app.structure.ml/agents.md) is a catastrophe simulator for reinsurers, reinsurance brokers and Lloyd's syndicates.
This repository holds the public MCP connector configuration and client manifests for `https://app.structure.ml/mcp`
(Official MCP Registry: `ml.structure/structure`).

[![Structure MCP connector on Glama](https://glama.ai/mcp/connectors/ml.structure/structure/badges/score.svg)](https://glama.ai/mcp/connectors/ml.structure/structure)

- **Alternative histories:** Simulates real floods, wildfires and earthquakes thousands of times, building by building, so catastrophe modelling, pricing and exposure teams can validate models against what a single observed history hides. Each catalog (such as the 2025 Eaton fire, the 2016 Ellicott City flood and the 1994 Northridge earthquake) includes ground-up and gross losses, annual rates, return periods, AAL and OEP.
- **Cascading effects & exposure data:** Traces cascading effects across supply chains and energy shocks, cleans and standardizes international exposure data so every region joins before a model runs, and scores wildfire runs against Sentinel-1 and Capella Synthetic Aperture Radar (SAR).
- **Sign-in:** OAuth 2.1 with Dynamic Client Registration and PKCE (`S256`), or a personal key `Authorization: Bearer st_...` from [app.structure.ml/_gate/account](https://app.structure.ml/_gate/account).

## Connect

### claude.ai and ChatGPT

Add a custom MCP connector with the URL:

```text
https://app.structure.ml/mcp
```

Sign in with your Structure account when prompted.

### Claude Code

OAuth over HTTP:

```bash
claude mcp add --transport http structure https://app.structure.ml/mcp
```

Or install the Claude Code plugin from this repository:

```bash
claude plugin marketplace add lukehollis/structure-mcp
claude plugin install structure@structure-mcp
```

### OpenAI Codex

```bash
codex mcp add structure --url https://app.structure.ml/mcp
```

### Cursor (`mcp.json`)

```json
{
  "mcpServers": {
    "structure": {
      "url": "https://app.structure.ml/mcp"
    }
  }
}
```

### VS Code (`.vscode/mcp.json`)

```json
{
  "servers": {
    "structure": {
      "type": "http",
      "url": "https://app.structure.ml/mcp"
    }
  }
}
```

### Gemini CLI

```bash
gemini extensions install https://github.com/lukehollis/structure-mcp
```

### Antigravity

```bash
agy mcp add structure https://app.structure.ml/mcp
```

## Tools

| Tool | What it does |
| --- | --- |
| `list_catalogs` | Lists catastrophe sister catalogs with peril, sister count, AAL, max ground-up loss and pricing fitness |
| `catalog_metrics` | Reads tabulated AAL (ground-up, gross, ceded, net) and OEP/AEP return-period losses |
| `find_sisters` / `get_sister` | Finds the worst, mildest or return-period-band alternative histories and their viewer links |
| `list_parameters` / `sister_matrix` | Crosses two physical parameters into a binned loss and AAL-share matrix |
| `catalog_models` | Reads the hazard solver, 3D terrain, weather forcing, exposure, vulnerability and validation behind a catalog |
| `catalog_sensitivity` | Measures how AAL, OEP and layer metrics move when hazard, vulnerability, exposure or frequency assumptions change |
| `quote_runs` / `start_runs` | Quotes and launches GPU animations of selected alternative histories |
| `quote_scenario` / `start_scenario` | Quotes and launches custom GPU scenarios (new fire ignitions or shifted/scaled flood storms) |
| `get_run` / `list_runs` / `cancel_run` | Reads finished run results, lists active or finished runs, or cancels a run |
| `get_sar_observations` / `evaluate_run_sar` | Evaluates wildfire runs against Sentinel-1 and Capella SAR overpasses and CAL FIRE DINS inspections |
| `request_study` / `list_requests` | Sends and tracks custom study requests for new events, perils or portfolios |

## Links

- Agent manual: [https://app.structure.ml/agents.md](https://app.structure.ml/agents.md)
- Privacy policy: [https://app.structure.ml/privacy](https://app.structure.ml/privacy)
- Terms of service: [https://app.structure.ml/terms](https://app.structure.ml/terms)
- Support: `hello@structure.ml`
