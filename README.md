# Banyan Florida Wealth Graph — Universal Agent Skill (`maam00/banyan-skill`)

> **67 Florida Counties · 65,543 Operating SMBs · 53,550 Clean Independent Founders · 48 Granular M&A Verticals · 10 FL Metros · 14 Remote MCP Tools · Zero Per-Seat SaaS Contracts**

Equip **Claude Code, Codex, Antigravity, Cursor, OpenClaw, and Clay** to source, underwrite, and shortlist clean independent Florida SMB M&A targets (PE-free by default, LLC-pierced real estate, DOL Form 5500 Cash Balance pensions, 5-Window Tripwires, FAA aircraft, and Sunbiz structural filings), then resolve verified owner cell phones and emails via **`treg`** for **`$0.05–$0.35 / target`**.

---

## 1. Install in 10 Seconds

### Universal Agent Skill (`skills.sh`)
```bash
npx skills add maam00/banyan-skill
```

### Provision a Free `$5.00` Starter API Key (No Credit Card)
```bash
export BANYAN_API_KEY="$(curl -sS -X POST https://api.banyanwealthgraph.com/v1/keys/starter | jq -r '.api_key')"
```
*(Discovery endpoints — `/v1/taxonomy`, `/v1/stats`, `/v1/pricing`, `/v1/backtest`, `/v1/buyers` — are free `$0.00` and unauthenticated. Invalid filters fail fast at `$0.00` with `did_you_mean` suggestions.)*

---

## 2. Connect via Claude Remote MCP, CLI (`uvx`), or OpenClaw

### Claude / Cursor / Antigravity Remote MCP (Streamable-HTTP)
- **Endpoint:** `https://api.banyanwealthgraph.com/mcp` (`14` read-only tools, `3` resources, `4` prompts)
- **Auth Header:** `Authorization: Bearer bny_live_...` *(optional for free discovery tools)*

```json
{
  "mcpServers": {
    "banyan": {
      "type": "http",
      "url": "https://api.banyanwealthgraph.com/mcp",
      "headers": {
        "Authorization": "Bearer ${BANYAN_API_KEY}"
      }
    }
  }
}
```

### Zero-Install CLI (`uvx banyan-cli`)
```bash
# Free discovery ($0.00)
uvx banyan-cli taxonomy
uvx banyan-cli stats

# Provision starter key ($5.00 credit)
uvx banyan-cli init

# 1-turn natural-language buy-box search ($0.05)
uvx banyan-cli search \
  --query "commercial roofing in tampa bay 1m to 3m ebitda with phone" \
  --preset compact \
  --limit 15 \
  --jsonl

# 5-Window "Call This Week" Tripwires ($0.10)
uvx banyan-cli tripwires --multi-only --has-contact --limit 10 --jsonl
```

### OpenClaw & Clay Kits Included
- **OpenClaw Thin Plugin:** [`plugins/openclaw/openclaw.plugin.json`](./plugins/openclaw/openclaw.plugin.json) & [`plugins/openclaw/README.md`](./plugins/openclaw/README.md)
- **Clay.com HTTP Enrichment & Webhook Kit:** [`registry/CLAY_SETUP.md`](./registry/CLAY_SETUP.md) & [`registry/clay_http_template.json`](./registry/clay_http_template.json)
- **MCP Registry Manifest:** [`registry/server.json`](./registry/server.json)

---

## 3. The 6-Stage BANYAN -> `treg` Verified Owner Cell & Email Waterfall (`$0.05–$0.35 / target`)

Banyan maintains **zero DPPA/TCPA consumer data-broker liability** by staying strictly on audited public corporate, property, pension, and federal records. To turn clean shortlisted Banyan founders into **verified direct owner cell phones and emails**, compose Banyan with real live **`treg`** routed endpoints:

```bash
treg secret add BANYAN_API_KEY --value "$BANYAN_API_KEY"
treg add banyan --base-url https://api.banyanwealthgraph.com --secret BANYAN_API_KEY
```

| Stage | Purpose | Command / Spend Cap |
| :---: | :--- | :--- |
| **0** | **Banyan Ground Truth** (`$0.05` search / `$0.50` dossier) | Pull clean independent finalists (`independent_only=true`): `primary_owner_name`, `entity_name`, `prin_addr1`, `city`, `zip5`, `verified_domain`, `extracted_phone`. |
| **1** | **Domain Fallback** *(only if `verified_domain` missing)* | `treg --json call treg.google.serp.maps --q "$company $city FL" -H "X-Treg-Route-Max-Cost: 0.03"` |
| **2** | **Owner Profile Resolution** | `treg --json call treg.people.search --name "$owner" --company "$company" --location "$city, FL" -H "X-Treg-Route-Max-Cost: 0.05"` |
| **3** | **Verified Work Email** | `treg --json call treg.people.email.find --name "$owner" --domain "$domain" -H "X-Treg-Route-Verify: strict" -H "X-Treg-Route-Domain-Match: strict" -H "X-Treg-Route-Max-Cost: 0.08"` |
| **4** | **Personal Email Fallback** *(only if Stage 3 missed)* | `treg --json call treg.people.email.find.personal --name "$owner" --company "$company" --location "$city, FL" -H "X-Treg-Route-Max-Cost: 0.10"` |
| **5** | **Verified Owner Cell Phone** | `treg --json call treg.people.phone.find --name "$owner" --company "$company" --location "$city, FL" -H "X-Treg-Route-Verify: name" -H "X-Treg-Route-Max-Cost: 0.15"` |
| **6** | **FL Ownership Grade (`A–F`)** | `treg --json call trestleiq.people.contact.verify --name "$owner" --phone "$phone" --email "$email" --address.street_line_1 "$addr" --address.city "$city" --address.state_code FL --address.postal_code "$zip5"` |

> **Non-Negotiable Compliance Guardrail (`HTTP 451 opted_out`):** If **any** `treg` or Banyan response returns HTTP **`451`** (`opted_out`), **STOP immediately** for that person/entity. Never retry, never fall back to personal email or phone lookup, and mark them suppressed.

---

## 4. Repository Contents & Empirical Benchmark

- [`skills/banyan/SKILL.md`](./skills/banyan/SKILL.md) — Complete agent operating manual, 14 MCP tools, cost schedule, and recipes.
- [`skill/references/schema.md`](./skill/references/schema.md) — Full `mv_opportunity_search` field dictionary, 48 verticals, 10 FL metros, 5 presets, and Glass-Box scoring formula.
- [`skills.sh.json`](./skills.sh.json) — Universal `skills.sh` manifest for `npx skills add maam00/banyan-skill`.
- **Empirical Out-of-Time Exit Benchmark (Zero PII, CC-BY-4.0):** [`maam00/fl-ma-exit-benchmark`](https://github.com/maam00/fl-ma-exit-benchmark)
- **Live API & `llms.txt`:** https://api.banyanwealthgraph.com/llms.txt

---

*Strict Public-Record & Non-Broker Notice: Banyan Wealth Graph is a public-record data & software provider — not a licensed Florida real estate broker, business broker, or investment adviser under Fla. Stat. Ch. 475 or Ch. 517.*
