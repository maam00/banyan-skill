# Banyan Florida Wealth Graph — OpenClaw / ClawHub Thin Plugin

Connect any **OpenClaw** agent directly to **Banyan's Remote Streamable-HTTP MCP server** (`https://api.banyanwealthgraph.com/mcp`, `14` read-only tools, `3` MCP resources, `4` prompts) with zero local database setup and zero per-seat SaaS contracts.

## Install & Configure

1. Provision a free **$5.00 starter API key** (no credit card required):
   ```bash
   curl -sS -X POST https://api.banyanwealthgraph.com/v1/keys/starter | jq -r '.api_key'
   ```
2. Install the plugin from this directory (or ClawHub) and set `BANYAN_API_KEY`:
   ```bash
   export BANYAN_API_KEY="bny_live_..."
   ```
3. Optional companion skill for multi-agent setups:
   ```bash
   npx skills add maam00/banyan-skill
   ```
4. Verify connectivity (free, `$0.00`):
   - Call MCP tool `banyan_discover()` (returns all 48 granular FL M&A verticals, 10 FL metros, 67 counties, 5 tripwires, and field presets).
   - Call MCP tool `banyan_credits()` to confirm your remaining balance.

---

## Autonomous Weekly Recipe: Tripwire -> `treg` Verified Owner Contact -> Slack

Schedule this OpenClaw automation every **Monday at 08:00 ET** (`0 8 * * 1`) to surface fresh high-conviction Florida founders entering an active M&A window, enrich verified direct contact details via `treg`, and deliver a concise deal digest to Slack for under **`$2.50 / week`**.

### Workflow Steps

1. **Pull Weekly 5-Window Tripwires (Banyan MCP — `$0.10`):**
   - Call `banyan_tripwires(multi_only=true, min_ebitda=750000, limit=5)` (or filter by `tripwire_code="MA_COUNSEL,CASH_BALANCE,SBA_PAYOFF,TRUST_DEED_DOMINO,IRS_TAX_LIEN"` and `county="tampa-bay"` / `"south-florida"`).
   - For the top `2–3` new `doc_num`s not yet posted to Slack, pull `banyan_dossier(doc_num=..., compact=true)` (`$0.50` each) to confirm LLC-pierced real estate, Cash Balance pension assets, and `why_now_one_liner`.

2. **Resolve Verified Owner Cell & Email via `treg` (`$0.05–$0.35 / target`):**
   - Register `treg` once:
     ```bash
     treg secret add BANYAN_API_KEY --value "$BANYAN_API_KEY"
     treg add banyan --base-url https://api.banyanwealthgraph.com --secret BANYAN_API_KEY
     ```
   - For each shortlisted founder (`primary_owner_name`, `entity_name`, `prin_addr1`, `city`, `zip5`, `verified_domain`), execute in strict order:
     1. If `verified_domain` is empty: `treg --json call treg.google.serp.maps --q "$company $city FL" -H "X-Treg-Route-Max-Cost: 0.03"`
     2. `treg --json call treg.people.search --name "$owner" --company "$company" --location "$city, FL" -H "X-Treg-Route-Max-Cost: 0.05"`
     3. `treg --json call treg.people.email.find --name "$owner" --domain "$domain" -H "X-Treg-Route-Verify: strict" -H "X-Treg-Route-Domain-Match: strict" -H "X-Treg-Route-Max-Cost: 0.08"`
     4. If work email misses: `treg --json call treg.people.email.find.personal --name "$owner" --company "$company" --location "$city, FL" -H "X-Treg-Route-Max-Cost: 0.10"`
     5. `treg --json call treg.people.phone.find --name "$owner" --company "$company" --location "$city, FL" -H "X-Treg-Route-Verify: name" -H "X-Treg-Route-Max-Cost: 0.15"`
     6. `treg --json call trestleiq.people.contact.verify --name "$owner" --phone "$phone" --email "$email" --address.street_line_1 "$addr" --address.city "$city" --address.state_code FL --address.postal_code "$zip5"`
   - **MANDATORY HTTP `451 opted_out` HARD STOP:** If ANY `treg` or Banyan response returns HTTP `451` (`opted_out`), stop immediately for that person/entity, skip all remaining waterfall steps, and do not post them to Slack.

3. **Post Compact Deal Digest to Slack:**
   - Format one block per verified target:
     - **Company & Geo:** `entity_name` (`doc_num`) — `city`, `county_name` FL (`subsector_tags`)
     - **Underwriting Snapshot:** Implied EBITDA (`est_ebitda_usd`), Implied EV (`implied_ev_range_usd`), SBA 7(a) Feasible (`sba_7a_feasible`), Pierced FL RE (`total_verified_re_usd`)
     - **Why Now:** `tripwire_codes` + `why_now_one_liner`
     - **Verified Owner Contact:** `primary_owner_name` | Verified Email | Verified Cell | TrestleIQ Ownership Grade (`A–F`)
     - **Run Cost Footer:** Exact Banyan + `treg` spend in USD and remaining balance.
