# ChemDBL MCP Server — Lab Chemical Inventory for ChatGPT, Claude & AI Agents

[![MCP Streamable HTTP](https://img.shields.io/badge/MCP-Streamable%20HTTP-2563eb)](https://chemdbl.com/mcp-lab-inventory)
[![OAuth 2.1](https://img.shields.io/badge/Auth-OAuth%202.1%20%2B%20Bearer-059669)](https://chemdbl.com/developers)
[![Read-Only](https://img.shields.io/badge/Scope-Read--Only-0f172a)](https://chemdbl.com/developers)

Connect your real-time laboratory chemical inventory to **ChatGPT Web, Claude.ai, Claude Code, Cursor, Codex, and Windsurf** so AI assistants can check what reagents are actually on your shelves while helping design experiments.

- **Remote MCP Endpoint**: `https://chemdbl.com/mcp`
- **Transport**: Streamable HTTP (`application/json`)
- **Authentication**: One-click **OAuth 2.1** (dynamic client registration) or Personal Read-Only Bearer API Key (`cdb_...`)
- **Documentation & OpenAPI 3.0**: `https://chemdbl.com/developers` (`https://chemdbl.com/api/v1/openapi.json`)
- **Free Tier Included**: Every free account (up to 100 chemicals) includes 1,000 MCP/API calls per day.

---

## Available MCP Tools (Strictly Read-Only)

| Tool | Description |
| :--- | :--- |
| `get_lab_overview` | Summarize bound lab inventory: total bottles, distinct chemicals, locations, low-stock & expiring counts. |
| `search_chemicals` | Search bottles by English name, CAS number, brand, purity, or storage location. |
| `check_availability` | Check a list of target reagents/CAS numbers at once to see whether your lab has enough remaining amount in stock. |
| `get_substance_by_cas` | Retrieve all bottles of a specific CAS number along with physical properties and UN GHS hazards. |
| `list_locations` | List cabinets, shelves, gloveboxes, and bottle counts per storage location. |
| `list_expiring_chemicals` | List expired or soon-to-expire reagents for lab safety and EHS audits. |

> **Security & Safety**: All MCP tokens are strictly **read-only** and permanently scoped to a single lab group (or personal inventory). AI assistants cannot add, edit, or delete bottles, and group owners can disable API access for their lab at any time.

---

## Quick Setup

### 1. ChatGPT Web / Claude.ai (One-Click OAuth 2.1)
1. Open **Settings → Connectors / Custom MCP** in ChatGPT or Claude.ai.
2. Add a new remote MCP server with URL:
   ```text
   https://chemdbl.com/mcp
   ```
3. Choose **OAuth** (leave Client ID / Secret blank — dynamic client registration is automatic).
4. Sign in to your [ChemDBL](https://chemdbl.com) account and click **Allow**.

### 2. Claude Code / Cursor / Codex (Bearer Token)
Create a read-only API key (`cdb_...`) at `https://chemdbl.com/profile#apiKeysCard`, then add:

```json
{
  "mcpServers": {
    "chemdb": {
      "type": "http",
      "url": "https://chemdbl.com/mcp",
      "headers": {
        "Authorization": "Bearer cdb_YOUR_API_KEY"
      }
    }
  }
}
```

### 3. Official `chemdb` Agent Skill (`SKILL.md`)
For local coding/research agents (Claude Code, Cursor, Codex), install our lightweight on-demand skill from `https://chemdbl.com/developers` to save context tokens.

---

## Free Public Chemistry Utilities (No Login Required)
- **Public CAS & UN GHS Safety Index (4,500+ compounds)**: https://chemdbl.com/cas
- **Printable UN GHS Bottle Label Maker**: https://chemdbl.com/tools/ghs-label-maker
- **Molarity & Dilution Calculator**: https://chemdbl.com/tools/molarity-calculator
- **Free EHS Chemical Inventory Excel Template**: https://chemdbl.com/templates/chemical-inventory-excel-template

## License
MIT (documentation & manifest). The hosted ChemDBL service is operated at [chemdbl.com](https://chemdbl.com).
