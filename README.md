# EU DORA KYB & Spain BORME Compliance MCP Server

[![AgentGrid EU DORA & Spain KYB MCP connector](https://glama.ai/mcp/connectors/actor.apify.agentgrid--spain-eu-kyb-dora-mcp/eu-dora-and-spain-kyb-verifier-vies-lei-borme-mcp/badges/score.svg)](https://glama.ai/mcp/connectors/actor.apify.agentgrid--spain-eu-kyb-dora-mcp/eu-dora-and-spain-kyb-verifier-vies-lei-borme-mcp)

Hosted, zero-retention, read-only **Model Context Protocol (MCP)** server combining **EC VIES REST (EU-27 + XI)**, **GLEIF LEI v1 (ISO 17442 Mod 97-10)**, and **Spain BOE/BORME Mercantile Registry XML**. Outputs `CLEAR` / `REVIEW` / `ESCALATE` verdicts, **OWASP formula-injection-safe CSV rows**, and deterministic **SHA-256 audit hashes**.

- **Apify Store Listing:** [https://apify.com/agentgrid/spain-eu-kyb-dora-mcp](https://apify.com/agentgrid/spain-eu-kyb-dora-mcp)
- **Hosted Endpoint:** `https://agentgrid--spain-eu-kyb-dora-mcp.apify.actor/mcp`
- **Free n8n Workflow Included:** [`n8n-template.json`](./n8n-template.json)

---

## Connect in 30 Seconds

### Claude Desktop / Cursor (`mcp.json`)
```json
{
  "mcpServers": {
    "spain-eu-kyb-dora": {
      "url": "https://agentgrid--spain-eu-kyb-dora-mcp.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer <YOUR_APIFY_TOKEN>"
      }
    }
  }
}
```

### n8n / HTTP (`POST /mcp`)
Import [`n8n-template.json`](./n8n-template.json) or call the endpoint directly:
```bash
curl -X POST "https://agentgrid--spain-eu-kyb-dora-mcp.apify.actor/mcp" \
  -H "Authorization: Bearer <YOUR_APIFY_TOKEN>" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"generate_kyb_dora_audit","arguments":{"vatNumber":"CZ04781228","lei":"315700DHB47UOCE2LE29"}}}'
```

---

## Available MCP Tools & Pricing

Pure Pay-Per-Event pricing on Apify Store (`$0.00` on invalid VAT syntax, failed LEI checksums, or VIES downtime; Bronze 10% / Silver 20% / Gold 30% volume discounts):

| Tool | Description | Price / 1,000 |
| :--- | :--- | :---: |
| `verify_eu_vat_vies` | EU-27 + XI VAT check with DE/ES privacy-redaction flags & rate-limit retries | **$4.00** |
| `lookup_gleif_lei` | Local ISO 17442 Mod 97-10 checksum + GLEIF v1 status, BICs & parent links | **$4.00** |
| `search_spain_borme` | Spain official BOE/BORME daily JSON summary & structured XML corporate acts | **$6.00** |
| `generate_kyb_dora_audit` | Combined `CLEAR`/`REVIEW`/`ESCALATE` verdict, OWASP CSV row & SHA-256 hash | **$8.00** |

---

> **Note:** This repository provides the public MCP configuration, Smithery/Glama metadata, and free n8n workflow template pointing to the hosted `agentgrid` server on Apify Store. Proprietary server source code is not included here.

## License
MIT
