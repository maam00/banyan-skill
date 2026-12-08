# BANYAN × Clay.com Distribution & Enrichment Setup Guide

Turn any Clay table of Florida SMBs, CRM leads, or PE buy-boxes into a PE-stripped, asset-pierced, Tripwire-scored Florida origination engine covering all **67 Florida counties** (`65,543` SMBs / `53,550` clean independent founders).

---

## Step 1 — Mint an Instant $5.00 Starter API Key (No Credit Card)

Run once in your terminal (or via `banyan init`):

```bash
curl -sX POST https://api.banyanwealthgraph.com/v1/keys/starter | jq -r .api_key
# -> bny_live_... (500¢ / $5.00 free starter credit)
```

Save the returned key in Clay under **Settings → Connections → Custom HTTP Header** (or paste into your HTTP API column headers):
- **Header Name:** `Authorization`
- **Header Value:** `Bearer bny_live_YOUR_KEY_HERE`

---

## Step 2 — Workflow A: Enrich & Strip PE Add-Ons (`POST /v1/enrich/batch`)

**Why use `/v1/enrich/batch` in Clay?**
- **Auto-strips PE & Stealth-PE add-ons** (`strip_pe: true`) so your outbound sequences never embarrassingly email a private equity portfolio company.
- **Pay-per-match only:** `10¢` per clean matched row — **`0¢` on misses and `0¢` on stripped PE rows**.
- Returns full intelligence in one call: implied EBITDA, pierced FL DOR real estate, operating building flag, 12m/24m competing-risks exit probabilities, 5-Window Tripwire codes & `why_now_summary`, verified phone/email/domain, verified revenue floor, and active IRS Federal Tax Liens (when present).

### Clay HTTP API Column Configuration
1. Add column → **Enrich Data** → **HTTP API**.
2. **Method:** `POST`
3. **Endpoint:** `https://api.banyanwealthgraph.com/v1/enrich/batch`
4. **Headers:**
   ```json
   {
     "Authorization": "Bearer bny_live_YOUR_KEY_HERE",
     "Content-Type": "application/json"
   }
   ```
5. **Body** (map your Clay columns — pass any subset of `doc_num`, `domain`, `company_name`, `city`, `county`, `fein`):
   ```json
   {
     "strip_pe": true,
     "records": [
       {
         "external_id": "{{Record ID}}",
         "company_name": "{{Company Name}}",
         "domain": "{{Website}}",
         "city": "{{City}}",
         "county": "{{County}}"
       }
     ]
   }
   ```
6. **Map Output Columns** from `results[0]`:
   - `results[0].matched` → **Clean FL Founder Match?**
   - `results[0].pe_stripped` → **PE / Stealth-PE Stripped?**
   - `results[0].strip_reason` → **PE Strip Evidence**
   - `results[0].doc_num` → **Sunbiz Doc Num**
   - `results[0].primary_owner_name` → **Principal Owner**
   - `results[0].est_ebitda_usd` → **Est. EBITDA ($)**
   - `results[0].total_verified_re_usd` → **Pierced FL RE ($)**
   - `results[0].p_any_exit_24m` → **24m Exit Prob**
   - `results[0].tripwire_codes` → **Active Tripwires**
   - `results[0].why_now_summary` → **Why-Now Outreach Hook**
   - `results[0].extracted_phone` / `results[0].extracted_contact_email` → **Verified Direct Contact**

> **Pro Tip (Bulk Pre-Enrichment before Clay):** For lists of 50–500 rows, run `banyan enrich-batch --input leads.csv --strip-pe --csv > clean_leads.csv` locally or against `/v1/enrich/batch`, then import `clean_leads.csv` straight into Clay for 1-call batch speed!

---

## Step 3 — Workflow B: Zero-GPU Buy-Box Twin Lookalike Sourcing (`POST /v1/twins`)

**Cost:** `25¢` flat per call (returns up to 100 clean independent FL founder twins with `similarity_score` 0–100 + `twin_reasons`).

### Clay "Write to Other Table" Setup
1. Create a **Buy-Box / Acquirer Seed Table** with columns like `PE Platform Name`, `Seed Doc Nums`, or `Target Sector` / `Target EBITDA`.
2. Add an **HTTP API** column:
   - **Method:** `POST`
   - **Endpoint:** `https://api.banyanwealthgraph.com/v1/twins`
   - **Body (Clone an Active FL PE Platform):**
     ```json
     {
       "acquirer_name": "{{PE Platform Name}}",
       "counties": ["palm-beach", "broward", "miami-dade"],
       "has_contact_only": true,
       "limit": 25
     }
     ```
   - **Or Body (Structured Buy-Box for Search Funds / Independent Sponsors):**
     ```json
     {
       "buy_box": {
         "sector": "construction-skilled-trades",
         "target_ebitda_usd": 1200000,
         "counties": ["palm-beach", "broward", "sarasota", "hillsborough"],
         "wants_re": true
       },
       "sba_searcher_ready_only": true,
       "has_contact_only": true,
       "limit": 25
     }
     ```
3. Add Clay's **Write to Other Table** action pointing at the `items` array so each operating twin becomes its own row in your **Outreach Table** with `similarity_score`, `twin_reasons`, `primary_owner_name`, `est_ebitda_usd`, `extracted_phone`, and `tripwire_codes` ready for personalized cold outreach!

---

## Step 4 — Workflow C: Live Tripwire Push into Clay (`POST /v1/webhooks`)

1. In Clay, create a new table using **Import Data from Webhook** and copy the Clay Webhook URL.
2. Register your key-scoped BANYAN webhook (0¢ CRUD):
   ```bash
   curl -sX POST https://api.banyanwealthgraph.com/v1/webhooks \
     -H "Authorization: Bearer $BANYAN_API_KEY" \
     -H "Content-Type: application/json" \
     -d '{
       "name": "Clay South FL Tripwires",
       "url": "https://api.clay.com/v3/sources/webhook/YOUR_HOOK_ID",
       "tripwire_codes": ["MA_COUNSEL", "CASH_BALANCE", "SBA_PAYOFF", "TRUST_DEED_DOMINO", "IRS_TAX_LIEN"],
       "counties": ["Palm Beach", "Broward", "Miami-Dade"],
       "min_ebitda": 750000
     }'
   ```
3. Preview live matching payloads safely with dry-run `dispatch: false` (5¢, zero outbound HTTP calls):
   ```bash
   curl -sX POST https://api.banyanwealthgraph.com/v1/webhooks/wh_YOUR_ID/test \
     -H "Authorization: Bearer $BANYAN_API_KEY" \
     -H "Content-Type: application/json" \
     -d '{"limit": 5, "dispatch": false}'
   ```
   When ready to send a sample event to populate your Clay table schema, pass `"dispatch": true`.

---

## Reference Template

Importable JSON template with exact field paths: [clay_http_template.json](clay_http_template.json).
