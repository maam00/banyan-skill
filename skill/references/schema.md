# Banyan Florida Wealth Graph (v4.2) — Schema, 48 Verticals, 10 FL Metros, Presets & Scoring

Reference manual for `banyan` CLI, `/v1/*` REST API, `POST /mcp` Streamable-HTTP MCP server (`14` tools, `3` resources, `4` prompts), and `treg call banyan.*`.

---

## 1. Computed 1-Turn Underwriting Fields & Field Presets (v4.2)

Every `/v1/search` and `banyan_search` row includes **6 computed 1-turn underwriting fields** (automatically included in `preset="compact"`):

| Field | Type | Description |
| :--- | :--- | :--- |
| `implied_ev_range_usd` | `object` | Instant implied enterprise value range (`low`, `mid`, `high`, multiple basis) |
| `sba_7a_feasible` | `boolean` | `TRUE` when target fits SBA 7(a) `$5M` loan-cap feasibility (`$400k–$1.25M` clean EBITDA) |
| `why_now_one_liner` | `string` | 100%-populated deterministic 1-sentence outreach/underwriting thesis |
| `subsector_tags` | `string[]` | Matched granular v4.2 vertical slugs (from the 48-vertical taxonomy) |
| `contact_summary` | `object` | Unified contact object (`verified_domain`, `extracted_phone`, `extracted_contact_email`, `named_contact_email`, `has_contact`) |
| `top_3_acquirers` | `string[]` | Parsed list of top active local FL PE roll-up acquirers |

### 5 Token-Optimized `FIELD_PRESETS` (`preset=`)

| Preset | Purpose | Notes |
| :--- | :--- | :--- |
| `compact` | **Default for MCP `banyan_search`** (~2.2k–3.5k tokens) | 14 crisp core keys + all 6 computed 1-turn underwriting fields |
| `sourcing` | High-density list building & screening | Identifiers, vertical/geo, financials, scores, and `why_now_one_liner` |
| `outreach` | Ready-to-dial / `treg` waterfall payloads | Owner, company, FL street address, `contact_summary`, tripwire thesis |
| `underwriting` | IC memo & credit sizing | Full financials, SBA bankability, pierced RE, pensions, OSHA/FMCSA, survival hazards |
| `full` | Complete row payload (REST default) | All serialized `mv_opportunity_search` fields + computed fields |

Field shorthand aliases accepted in `fields=`: `ebitda` -> `est_ebitda_usd`, `phone` -> `extracted_phone`, `email` -> `extracted_contact_email`, `owner` -> `primary_owner_name`, `score` -> `banyan_composite_score`, `re` -> `total_verified_re_usd`, `subsector` -> `target_subsector`.

---

## 2. Core Search Field Dictionary (`mv_opportunity_search`)

Use these exact names in `--fields` (CLI), `fields=` (REST), or `fields` (MCP `banyan_search`):

| Field | Type | Description |
| :--- | :--- | :--- |
| `doc_num` | `string` | Florida Sunbiz document number (primary key, e.g. `M21650`, `539867`, `P94000080572`) |
| `entity_name` | `string` | Active Sunbiz legal operating entity name |
| `biz_norm` | `string` | Uppercase legal-stopword-stripped entity name used for matching |
| `filing_type` | `string` | Sunbiz filing type (`DOMP`, `DOMNP`, `FLAL`, `FORP`, `FORL`, etc.) |
| `file_date` / `file_year` | `string` / `int` | Sunbiz incorporation date (`MMDDYYYY`) and year |
| `entity_age_yrs` | `integer` | Operating tenure in years |
| `fein` | `string` | Federal Employer Identification Number (deduplication key) |
| `prin_addr1` | `string` | Operating principal street address |
| `prin_city` / `city` | `string` | Principal operating city (`city` is serialized alias of `prin_city`) |
| `prin_zip5` / `zip5` | `string` | 5-digit ZIP code (`zip5` is serialized alias of `prin_zip5`) |
| `county_name` | `string` | Florida county name across all 67 FL counties (e.g. `Palm Beach`, `Saint Johns`, `DeSoto`) |
| `sector_label` / `sector_slug` | `string` | Canonical broad operating industry sector label and URL-safe slug |
| `target_subsector` | `string` | Canonical DB subsector code (e.g. `ROOFING_EXTERIOR`, `HVAC_MECHANICAL_PLUMBING`) |
| `primary_owner_name` | `string` | Primary Sunbiz principal / officer name |
| `officers_str` | `string` | Pipe-delimited officer roster (`TITLE: Name`) |
| `unique_person_officers` | `integer` | Count of deduplicated natural-person officers |
| `has_sr_jr_succession` / `is_family_owned` | `boolean` | Explicit `SR`/`JR` pair or multi-officer shared surname |
| `filed_late_2026` | `boolean` | 2026 Sunbiz Annual Report filed after May 1 statutory deadline |
| `ra_name` / `is_ra_addr` | `string` / `bool` | Registered Agent name & quarantined RA/CMRA super-node flag |
| `has_cash_balance_db`, `max_plan_assets`, `total_employer_contrib`, `plan_participants` | `bool` / `num` / `int` | DOL Form 5500 Cash Balance / DB pension sponsorship, assets, contributions, and participants |
| `ppp_jobs`, `est_annual_payroll`, `bank_lender` | `int` / `num` / `str` | SBA PPP 150k+ verified jobs retained, implied payroll, and relationship bank |
| `total_ffe_value` | `integer` | FL DOR NAP tangible personal property / equipment assessment (USD) |
| `sister_llc_cnt`, `total_parcel_cnt`, `total_verified_re_usd`, `llc_re_value`, `personal_re_value`, `cre_value`, `homestead_value`, `owns_operating_building`, `pierced_re_llc_names` | `int` / `bool` / `str` | LLC-pierced Florida DOR real estate across all 67 counties (zero double-count) |
| `aircraft_cnt`, `has_jet_or_turbine`, `aircraft_summary` | `int` / `bool` / `str` | Linked FAA-registered aircraft counts, turbine/jet flag, and N-number summary |
| `recent_event_cnt`, `recent_events` | `int` / `str` | Matched recent daily Sunbiz corporate transition events |
| `verified_hard_asset_floor_usd` | `number` | Conservative Verified Hard Asset Floor (RE + FF&E + pension + aircraft) |
| `banyan_composite_score`, `deal_quality_score`, `sell_propensity_score`, `exit_readiness_score` | `integer` | Dual-Axis Institutional Composite (`0–100`), Deal Quality (`0–100`), and empirically backtested Sell Propensity (`0–100`, 5-fold CV AUC `0.6555`, D10 `2.40x` / F-reorg `2.90x`) |
| `clean_independent_founder_flag`, `is_likely_pe_or_institutional`, `pe_evidence`, `is_likely_franchise_or_chain`, `is_non_buyable_entity` | `bool` / `str` | PE-free independence hygiene flags (default `independent_only=true`) |
| `est_revenue_usd`, `est_ebitda_usd`, `ebitda_margin_pct`, `sba_bankability_score`, `sba_sweet_spot_flag`, `rollup_heat_tier` | `num` / `int` / `bool` / `str` | NAICS-calibrated revenue/EBITDA estimates, SBA bankability, and PE roll-up heat (`HOT`/`WARM`/`NICHE`) |
| `re_overhang_ratio`, `land_rich_tired_flag`, `building_appreciation_mult`, `recent_trust_or_estate_deed_flag`, `sba_payoff_window_flag`, `sba_next_payoff_year` | `num` / `bool` / `int` | RE overhang, 2025–2026 SDF trust/estate deed catalysts, and 2024–2027 SBA payoff cliff |
| `osha_matched`, `osha_employees_latest`, `osha_yoy_emp_pct`, `osha_headcount_trend`, `fmcsa_power_units`, `cms_max_est_age`, `cms_retirement_age_60plus` | `bool` / `num` / `int` / `str` | OSHA 300A headcount velocity (`GROWING`/`STABLE`/`SHRINKING`), FMCSA truck fleets, and CMS clinician ages |
| `p_any_exit_12m`, `p_any_exit_24m`, `p_pe_exit_24m`, `p_retire_winddown_24m`, `p_re_recap_24m`, `primary_exit_path`, `expected_exit_window` | `num` / `str` | Competing-Risks Survival calibrated cumulative incidence probabilities (5-fold zero-leakage CV) |
| `ma_advisor_signal_flag`, `ma_advisor_evidence`, `domino_contagion_tier`, `peer_ma_wave_24m_cnt` | `bool` / `str` / `int` | FL M&A counsel/advisor RA fingerprinting and local County×Sector PE Roll-Up Domino Contagion (`SURGE`/`ACTIVE`/`QUIET`) |
| `verified_domain`, `copyright_year`, `digital_decay_flag`, `wayback_unchanged_years`, `extracted_phone`, `extracted_contact_email`, `named_contact_email`, `stealth_pe_banner_flag` | `str` / `int` / `bool` | Statewide Website Pulse + Wayback CDX decay, verified phone/email, and `9/9` Stealth-PE banner catches |
| `tripwire_count`, `tripwire_codes`, `primary_tripwire`, `tripwire_priority_score`, `tripwire_urgency_tier`, `why_now_window`, `why_now_summary` | `int` / `str` | 5-Window "Call This Week" Tripwire Radar (`MA_COUNSEL`, `CASH_BALANCE`, `SBA_PAYOFF`, `TRUST_DEED_DOMINO`, `IRS_TAX_LIEN`) |
| `signals`, `score_breakdown`, `quality_breakdown` | `string[]` / `object[]` | Human-readable verified signal badges and structured Glass-Box score audits |

---

## 3. Full Dossier Envelope (`GET /v1/dossier/{doc_num}?compact=true`)

Top-level keys:
- `summary`: Full unmasked `mv_opportunity_search` row (pass `compact=true` — default in MCP `banyan_dossier` — to strip `null`, `false`, `0`, and empty keys for ~63% fewer tokens)
- `signals`, `score_breakdown`, `officers`, `sister_entities`, `parcels`, `aircraft`, `events`

---

## 4. 48 Unbundled Granular M&A Verticals (`vertical=` / `GET /v1/taxonomy`)

- **Trades & Field Services (19):** `hvac`, `plumbing`, `mechanical_contractor`, `electrical`, `fire_protection`, `security_alarms`, `roofing`, `windows_glass_exterior`, `landscaping`, `pool_service`, `pest_control`, `water_restoration`, `janitorial`, `waste_environmental`, `paving_concrete`, `fencing`, `solar`, `commercial_gc`, `residential_homebuilder`
- **Industrial & Logistics (9):** `precision_manufacturing`, `printing_signage`, `building_supply_dist`, `wholesale_distribution`, `food_bev_dist`, `freight_logistics`, `towing`, `aerospace_mro`, `equipment_rental`
- **Healthcare (10):** `dental`, `veterinary`, `dermatology`, `optometry`, `medspa`, `home_health`, `physical_therapy`, `behavioral_health`, `pharmacy_lab`, `senior_care`
- **B2B, Auto, Marine & Niche (17):** `it_msp`, `insurance_agency`, `accounting_cpa`, `engineering`, `architecture_surveying`, `testing_inspection`, `car_wash`, `auto_collision`, `auto_dealerships`, `marine_marina`, `hoa_property_mgmt`, `staffing`, `childcare`, `laundromat_dry_cleaning`, `funeral_homes`, `marketing_agency`, `title_escrow`
- **Pass-through:** All 45 canonical `target_subsector` DB codes (e.g. `ROOFING_EXTERIOR`, `ASC_SURGERY`, `CARDIOLOGY_VASCULAR`) plus natural aliases (`roofer`, `ac`, `plumber`, `cpa`, `msp`, `vet`, `pest`, `pools`, `restoration`, `body-shop`, `tic`).

## 5. 10 Florida Metro Shortcuts (`metro=` or `county=`)

| Metro Slug | Aliases | Constituent Florida Counties |
| :--- | :--- | :--- |
| `south-florida` | `soflo`, `tri-county`, `miami-metro` | Miami-Dade, Broward, Palm Beach |
| `tampa-bay` | `suncoast` | Hillsborough, Pinellas, Pasco, Hernando, Manatee, Sarasota, Polk |
| `central-florida` | `orlando-metro`, `i4-corridor` | Orange, Seminole, Osceola, Lake, Volusia, Polk, Brevard |
| `southwest-florida` | `swfl`, `naples-fort-myers` | Lee, Collier, Charlotte, Sarasota, Manatee |
| `north-florida` | `first-coast`, `jacksonville-metro` | Duval, Saint Johns, Clay, Nassau, Baker |
| `panhandle` | `emerald-coast`, `nw-fl` | Escambia, Santa Rosa, Okaloosa, Walton, Bay, Leon, Wakulla, Gadsden, Gulf, Franklin, Jefferson, Jackson, Holmes, Washington, Calhoun, Liberty |
| `treasure-coast` | — | Martin, Saint Lucie, Indian River |
| `space-coast` | — | Brevard |
| `gainesville-ocala` | `north-central-fl` | Alachua, Marion, Columbia, Suwannee, Levy, Putnam, Bradford, Citrus, Sumter |
| `florida-keys` | `keys` | Monroe |

*(County alias resolver automatically normalizes `st-johns` -> `Saint Johns`, `st-lucie` -> `Saint Lucie`, `desoto` -> `DeSoto`, and ~25 FL city aliases such as `boca`, `west-palm`, `clearwater`, `daytona`, `lakeland`, `cape-coral`, `key-west`.)*

---

## 6. Broad Canonical Sector Slugs (`sector=`)

`professional-legal-engineering`, `medical-dental-practices`, `other-operating-smb`, `construction-skilled-trades`, `real-estate-financial-services`, `industrial-mfg-logistics`, `hospitality-restaurants`, `commercial-home-services`, `wholesale-distribution`, `auto-marine-aviation`

---

## 7. Glass-Box Exit Readiness Score (`0–100`) & Hard Asset Floor Formula

$$\text{exit\_readiness\_score} = \min\Big(100,\; \text{pts\_tenure} + \text{pts\_cash\_balance} + \text{pts\_governance} + \text{pts\_owns\_building} + \text{pts\_wealth} + \text{pts\_late\_filing} + \text{pts\_recent\_event}\Big)$$

| Component | Column | Max Pts | Exact Rule |
| :--- | :--- | :---: | :--- |
| Entity Tenure | `pts_tenure` | `25` | `>= 25 yrs` -> `25`; `>= 15 yrs` -> `18`; `>= 10 yrs` -> `10`; else `0` |
| Cash Balance / DB Pension | `pts_cash_balance` | `25` | `has_cash_balance_db == TRUE` -> `25`; else `0` |
| Succession & Governance | `pts_governance` | `15` | Solo principal (`unique_person_officers = 1` & `more_than_6_officers != 'Y'`) -> `15`; OR `has_sr_jr_succession` -> `15`; OR `is_family_owned` -> `8`; else `0` |
| Owns Operating Building | `pts_owns_building` | `15` | `owns_operating_building == 1` -> `15`; else `0` |
| Pierced FL Real Estate | `pts_wealth` | `10` | `total_verified_re_usd >= $2,000,000` -> `10`; `>= $1,000,000` -> `5`; else `0` |
| Late 2026 Annual Report | `pts_late_filing` | `10` | `filed_late_2026 == TRUE` (filed after May 1) -> `10`; else `0` |
| Recent Sunbiz Event | `pts_recent_event` | `10` | `recent_events IS NOT NULL` -> `10`; else `0` |

**Conservative Verified Hard Asset Floor (`verified_hard_asset_floor_usd`):**
```text
total_verified_re_usd + total_ffe_value + max_plan_assets
+ ($2,500,000 if has_jet_or_turbine else ($350,000 if aircraft_cnt > 0 else $0))
```

---

## 8. Sunbiz Radar Codes & Billing / Error Guardrails

- **CRITICAL / HIGH Sunbiz Codes:** `CORAPCONV` (Corp-to-LLC F-reorg), `CORAPMER` (Merger), `CORLCDSMEM` (LLC Member Dissociation), `CORLCRACHG` (RA/Office Change), `CORAPVOLDS` / `CORLCVOLDS` / `CORLCVLDSI` (Voluntary Dissolution).
- **Pre-Debit Guardrails:** Pass `X-Banyan-Max-Cost-Micro` header on REST `/v1/search` and `/v1/enrich/batch` (or `max_cost_cents` on MCP `banyan_export_shortlist`). Invalid filter values fail fast **before debiting** (`0¢`, HTTP `422`) with `did_you_mean` suggestions and `taxonomy_endpoint: "/v1/taxonomy"`.
- **Metering Envelope:** JSON responses include `_billing: {"cost_cents", "cost_usd", "cost_micro_usd", "balance_cents"}` alongside `X-Banyan-Cost-Cents`, `X-Banyan-Cost-Micro`, and `X-Banyan-Balance-Cents` headers.
- **CLI Exit Codes (`<sysexits.h>`):** `0` (`EX_OK`), `64` (`EX_USAGE` / `422` invalid filter), `70` (`EX_SOFTWARE`), `77` (`EX_NOPERM`), `78` (`EX_CONFIG` / `402` credits).
