---
name: banyan
description: >-
  Queries the Banyan Florida Private Wealth and Boomer-Transition Graph across all 67 Florida
  counties via Remote MCP (`https://api.banyanwealthgraph.com/mcp`, 14 tools), `banyan` CLI,
  `/v1/*` REST API, or `treg call banyan.*` to source clean independent Florida operating SMB M&A
  targets across 48 granular verticals and 10 FL metros, run 1-turn natural-language buy-box
  shortlists, pierce holding-company LLC real estate veils, inspect Cash Balance pensions and FAA
  aircraft, monitor 5-Window Tripwires (incl. IRS Tax Liens) and Sunbiz structural filings, and
  compose verified owner cell/email contact waterfalls via `treg` ($0.05-$0.35/target). Use for
  Florida off-market SMB M&A sourcing, SBA 7(a) search funds, PE add-on origination, and private
  hard-asset underwriting. Do not use for public equities, non-Florida companies, consumer credit
  checks, or residential home buying.
compatibility:
  - claude-code
  - codex
  - antigravity
  - cursor
  - openclaw
metadata:
  author: "Banyan Florida Wealth Graph"
  version: "4.2.0"
  install: "npx skills add maam00/banyan-skill"
  mcp_url: "https://api.banyanwealthgraph.com/mcp"
---

# Banyan Florida Wealth Graph (v4.2 — 67 FL Counties, 48 Verticals, 10 FL Metros)

Banyan fuses Florida Sunbiz corporate/officer/event filings, all **67 FL DOR 2026F** county real estate, tangible FF&E & SDF trust/estate deeds, DOL Form 5500 Cash Balance pensions, OSHA 300A workforce velocity, FMCSA truck fleets, SBA 7(a)/504 payoff windows, CMS clinician ages, FAA aircraft, SEC Form D, EPA FRS, Competing-Risks Survival Hazards, M&A Advisor Fingerprinting, PE Roll-Up Domino Contagion, 5-Window "Call This Week" Tripwire Radar (incl. `IRS_TAX_LIEN`), Statewide Website Pulse + Wayback CDX (`9/9` Stealth-PE banner detection), and Zero-GPU Buy-Box Twin Search into an auditable, zero-hallucination institutional wealth graph (**65,543 SMBs / 53,550 clean independent founders**).

- **Clean by Default:** `independent_only=true` hides PE-backed, Stealth-PE-banner-caught, institutional, franchises, and non-buyables; `exclude_zombies=true` and `exclude_overseas_parents=true` run automatically while preserving Delaware `FORP`/`FORL` targets.
- **Zero-Charge Invalid Filter Guard:** Unknown `vertical`, `metro`, `county`, `tripwire_code`, `sort`, or `fields` fail fast **before billing** (`$0.00`, HTTP `422`) with RapidFuzz `did_you_mean` suggestions.
- **Zero DPPA/TCPA Broker Liability:** Banyan supplies verified corporate/public-record owner truth (`primary_owner_name`, `prin_addr1`, `verified_domain`, `extracted_phone`, `extracted_contact_email`). Direct personal cell/email discovery composes cleanly with **`treg`** below.

---

## 1. One-Turn Discovery Protocol (Always Run First — `$0.00`)

Before spending credits, call discovery **once** (free, unauthenticated) to inspect live counts, all 48 vertical slugs, 10 FL metros, 5 tripwires, and field presets:

- **MCP (preferred):** `banyan_discover()` (or read resource `banyan://taxonomy`), `banyan_pricing()`, `banyan_stats()`
- **CLI:** `banyan taxonomy` (alias `banyan discover`), `banyan pricing`, `banyan stats`, `banyan buyers --limit 15`
- **REST:** `GET https://api.banyanwealthgraph.com/v1/taxonomy`
- **`treg` CLI:** `treg --json call banyan.meta.taxonomy`

Provision a free **$5.00 (500¢) starter API key** (no credit card):
```bash
banyan init
# or via curl:
curl -sS -X POST https://api.banyanwealthgraph.com/v1/keys/starter | jq -r '.api_key'
```

---

## 2. 48 Unbundled M&A Verticals & 10 FL Metro Shortcuts

Always prefer granular `vertical=` (supports comma-separated OR lists & natural aliases like `roofer` -> `roofing`, `ac` -> `hvac`, `plumber` -> `plumbing`, `cpa` -> `accounting_cpa`, `msp` -> `it_msp`, `vet` -> `veterinary`) and `metro=` over coarse broad sectors:

- **Trades & Field Services:** `hvac`, `plumbing`, `mechanical_contractor`, `electrical`, `fire_protection`, `security_alarms`, `roofing`, `windows_glass_exterior`, `landscaping`, `pool_service`, `pest_control`, `water_restoration`, `janitorial`, `waste_environmental`, `paving_concrete`, `fencing`, `solar`, `commercial_gc`, `residential_homebuilder`
- **Industrial & Logistics:** `precision_manufacturing`, `printing_signage`, `building_supply_dist`, `wholesale_distribution`, `food_bev_dist`, `freight_logistics`, `towing`, `aerospace_mro`, `equipment_rental`
- **Healthcare:** `dental`, `veterinary`, `dermatology`, `optometry`, `medspa`, `home_health`, `physical_therapy`, `behavioral_health`, `pharmacy_lab`, `senior_care`
- **B2B, Auto, Marine & Niche:** `it_msp`, `insurance_agency`, `accounting_cpa`, `engineering`, `architecture_surveying`, `testing_inspection`, `car_wash`, `auto_collision`, `auto_dealerships`, `marine_marina`, `hoa_property_mgmt`, `staffing`, `childcare`, `laundromat_dry_cleaning`, `funeral_homes`, `marketing_agency`, `title_escrow`
- **10 FL Metros (`metro=` or inside `county=`):** `south-florida` (`soflo`/`tri-county`), `tampa-bay` (`suncoast`), `central-florida` (`orlando-metro`), `southwest-florida` (`swfl`), `north-florida` (`first-coast`), `panhandle` (`emerald-coast`), `treasure-coast`, `space-coast`, `gainesville-ocala`, `florida-keys` (`keys`). County/city aliases (`st-johns`, `st-lucie`, `desoto`, `boca`, `clearwater`, `naples`, `lakeland`, `sarasota`, etc.) resolve automatically.

---

## 3. Token-Efficient 1-Turn Underwriting & Natural-Language Buy-Box

### Natural-Language `query` + `preset`
Pass a plain-English buy-box directly into `query=` and choose a token-optimized `preset`:
- **`preset="compact"`** (MCP default for `banyan_search`, ~2.2k–3.5k tokens): 14 crisp core keys + **6 computed 1-turn underwriting fields**:
  - `implied_ev_range_usd` — instant valuation range
  - `sba_7a_feasible` — boolean SBA 7(a) $5M cap check
  - `why_now_one_liner` — 100%-populated thesis sentence
  - `subsector_tags` — matched granular vertical slugs
  - `contact_summary` — unified domain/phone/email dict
  - `top_3_acquirers` — parsed local FL PE buyer list
- **`preset="sourcing"`** | **`preset="outreach"`** | **`preset="underwriting"`** | **`preset="full"`**

### 1-Call Shortlist Export (`banyan_export_shortlist`)
For executive buyer memos in a single MCP turn, call `banyan_export_shortlist`:
```json
{
  "query": "commercial roofing in tampa bay 1m to 3m ebitda with phone",
  "limit": 15,
  "include_top_dossiers": 3,
  "format": "markdown",
  "max_cost_cents": 200
}
```
- Pre-debit `max_cost_cents` (MCP) and `X-Banyan-Max-Cost-Micro` header (REST) prevent runaway spend.
- On `banyan_dossier`, keep **`compact=true`** (default in MCP) to strip null/false/zero summary keys (~63% smaller).

---

## 4. Complete Tool & Cost Schedule (14 Remote MCP Tools)

| MCP Tool | CLI / REST Equivalent | Cost | Billing & Guardrails |
| :--- | :--- | ---: | :--- |
| `banyan_discover` | `banyan taxonomy` / `GET /v1/taxonomy` | **0¢** | Free, unauthenticated (48 verticals, 10 metros, presets) |
| `banyan_stats` | `banyan stats` / `GET /v1/stats` | **0¢** | Free, unauthenticated |
| `banyan_pricing` | `banyan pricing` / `GET /v1/pricing` | **0¢** | Free, unauthenticated |
| `banyan_backtest` | `banyan backtest` / `GET /v1/backtest` | **0¢** | Free, unauthenticated |
| `banyan_buyers` | `banyan buyers` / `GET /v1/buyers` | **0¢** | Free, unauthenticated |
| `banyan_credits` | `banyan credits balance` / `GET /v1/credits/balance` | **0¢** | Free, Bearer auth |
| `banyan_search` | `banyan search` / `GET /v1/search` | **5¢+** | 5¢ for `<=25` rows + 1¢/row >25; default `preset="compact"`; `0¢` on HTTP 422 |
| `banyan_export_shortlist` | MCP composite (`search` + top `dossier`s) | **5¢+** | 5¢–30¢ search + 50¢ × `include_top_dossiers` (0–5); enforces `max_cost_cents` |
| `banyan_tripwires` | `banyan tripwires` / `GET /v1/tripwires` | **10¢** | 5-Window Radar (`MA_COUNSEL`, `CASH_BALANCE`, `SBA_PAYOFF`, `TRUST_DEED_DOMINO`, `IRS_TAX_LIEN`) |
| `banyan_radar` | `banyan radar` / `GET /v1/radar` | **10¢** | Live Sunbiz structural conversions/mergers/dissolutions/RA switches |
| `banyan_enrich` | `banyan enrich` / `GET /v1/enrich` | **15¢** | Charged **only on match** (`0¢` on miss) |
| `banyan_enrich_batch` | `banyan enrich-batch` / `POST /v1/enrich/batch` | **10¢/hit** | Up to 500 REST / 50 MCP; strips PE/Stealth-PE at `0¢`; `0¢` on miss |
| `banyan_twins` | `banyan twins` / `POST /v1/twins` | **25¢** | Zero-GPU Buy-Box Twin Search (acquirer, 1–10 seeds, or `buy_box`) |
| `banyan_dossier` | `banyan dossier` / `GET /v1/dossier/{doc_num}` | **50¢** | Full LLC-pierced tree + FL DOR parcels + pensions + FAA (`0¢` on 404; default `compact=true`) |

**MCP Resources (`0¢`):** `banyan://taxonomy`, `banyan://pricing`, `banyan://schema/fields`
**MCP Prompts:** `source-fl-buybox`, `roast-my-target-list`, `clone-pe-rollup`, `call-this-week-radar`

---

## 5. High-Conviction Sourcing Recipes

```bash
# 1. Natural-language buy-box search in compact 1-turn format (5¢)
banyan search \
  --query "commercial roofing in tampa bay 1m to 3m ebitda with phone" \
  --preset compact \
  --limit 15 \
  --jsonl

# 2. SBA 7(a) cap-eligible, asset-light HVAC/Plumbing targets in South Florida (5¢)
banyan search \
  --vertical hvac,plumbing \
  --metro south-florida \
  --sba-7a-cap \
  --asset-light \
  --preset outreach \
  --limit 20 \
  --csv --out soflo_hvac_plumbing.csv

# 3. 5-Window "Call This Week" Tripwire convergence (10¢) -> Compact Dossier (50¢)
banyan tripwires --multi-only --has-contact --limit 5 --jsonl \
| jq -r '.doc_num' \
| while read -r doc; do banyan dossier "$doc" --compact --json; done

# 4. Batch-enrich & PE-strip an inbound CRM CSV (10¢/clean match, 0¢ on PE/misses)
banyan enrich-batch --input targets.csv --strip-pe --jsonl

# 5. Clone an active FL PE roll-up platform into clean independent founder twins (25¢)
banyan twins --acquirer "Dental Care Alliance" --has-contact --limit 15 --jsonl
```

---

## 6. BANYAN -> `treg` Verified Owner Cell & Email Waterfall (`$0.05–$0.35 / target`)

Banyan stays strictly zero-broker-liability (zero DPPA/TCPA consumer data brokerage). To resolve **verified direct owner cell phones and personal/work emails** for shortlisted Banyan founders, chain Banyan with real live **`treg`** routed endpoints:

### Setup (`treg` CLI)
```bash
treg secret add BANYAN_API_KEY --value "$BANYAN_API_KEY"
treg add banyan --base-url https://api.banyanwealthgraph.com --secret BANYAN_API_KEY
```

### 6-Stage Cost-Capped Waterfall (`$0.05–$0.35 / target`)
1. **Banyan Ground Truth (`$0.05` batch / `$0.50` dossier):** Pull `primary_owner_name`, `entity_name`, `prin_addr1`, `city`, `zip5`, `verified_domain`, `extracted_phone`.
2. **Domain Fallback (only if `verified_domain` missing):** `treg --json call treg.google.serp.maps --q "$company $city FL" -H "X-Treg-Route-Max-Cost: 0.03"`
3. **Owner Profile Resolution:** `treg --json call treg.people.search --name "$owner" --company "$company" --location "$city, FL" -H "X-Treg-Route-Max-Cost: 0.05"`
4. **Verified Work Email:** `treg --json call treg.people.email.find --name "$owner" --domain "$domain" -H "X-Treg-Route-Verify: strict" -H "X-Treg-Route-Domain-Match: strict" -H "X-Treg-Route-Max-Cost: 0.08"`
5. **Personal Email Fallback (only if Step 4 missed):** `treg --json call treg.people.email.find.personal --name "$owner" --company "$company" --location "$city, FL" -H "X-Treg-Route-Max-Cost: 0.10"`
6. **Verified Owner Cell Phone:** `treg --json call treg.people.phone.find --name "$owner" --company "$company" --location "$city, FL" -H "X-Treg-Route-Verify: name" -H "X-Treg-Route-Max-Cost: 0.15"`
7. **FL Ownership Grade (`A–F`):** `treg --json call trestleiq.people.contact.verify --name "$owner" --phone "$phone" --email "$email" --address.street_line_1 "$addr" --address.city "$city" --address.state_code FL --address.postal_code "$zip5"`

### Non-Negotiable Compliance & Cost Rules
- **HTTP `451 opted_out` HARD STOP:** If ANY `treg` or Banyan response returns HTTP **`451`** (`opted_out`), **STOP immediately** for that person/company. Never retry, never fall back to personal email or phone lookup, and mark them suppressed.
- **Strict Spend Caps:** Always set `X-Treg-Route-Max-Cost` on every routed `treg` call and `X-Banyan-Max-Cost-Micro` / `max_cost_cents` on Banyan batch/shortlist calls.
- **Filter First, Waterfall Last:** Only run Stages 2–7 on clean independent Banyan finalists (`independent_only=true`, `min_ebitda`, `why_now_one_liner` confirmed).

---

## 7. Semantic Exit Codes & Recovery

| Exit Code | Constant | Meaning | Agent Recovery |
| :---: | :--- | :--- | :--- |
| `0` | `EX_OK` | Success | Parse `stdout` JSON/JSONL/CSV |
| `64` | `EX_USAGE` | Invalid filter, vertical, county, or `doc_num` (`0¢` HTTP `422`) | Read `did_you_mean` in `stderr` JSON or call `banyan taxonomy` |
| `70` | `EX_SOFTWARE` | API unreachable, 5xx, or local DuckDB error | Check server URL or retry with `--local` if DuckDB exists |
| `77` | `EX_NOPERM` | Missing or invalid Bearer key | Run `banyan init` or set `BANYAN_API_KEY` |
| `78` | `EX_CONFIG` | HTTP 402 insufficient credits or spend cap exceeded | Check `balance_cents`/`cost_cents`; run `banyan credits topup --pack solo_25 --open` |

## Detailed Reference

See [skill/references/schema.md](../../skill/references/schema.md) for the complete `mv_opportunity_search` field dictionary, 48 verticals, 10 FL metros, 5 field presets, Glass-Box scoring formula, and Sunbiz event codes.
