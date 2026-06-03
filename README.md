# Foundation-EU-Business-Stress-Tester

**Proof of Concept** · Module 1: Launch Viability

A deterministic, hallucination-free tool that stress-tests business ideas before you commit capital. You put in numbers — it runs the math, exposes the risks, and tells you how long your money lasts under three scenarios: best case, reality, and disaster.

**Currently supported: 🇵🇱oland (JDG — sole proprietorship, 2026 tax rules)**  
Other EU jurisdictions (🇨🇿Z, 🇩🇪E, 🇪🇪E, 🇱🇹T) — in development.

---

## What it does

You provide six inputs:

| Input | Description |
|---|---|
| `capital` | Starting capital (PLN) |
| `runway_goal` | Target runway in months |
| `experience` | `0` = first-time founder, `1` = experienced |
| `partners` | Number of co-founders |
| `estimated_revenue_monthly` | Expected monthly revenue (PLN) |
| `language` | `1` = no Polish (language barrier), `0` = Polish speaker |

It returns three runway projections + a risk profile:

| Scenario | What it models |
|---|---|
| **Rose-tinted glasses** | Income from month 1, no friction, experienced founder |
| **EU Reality** | Your actual parameters, real ZUS phases, real launch delays |
| **Full catastrophe** | Capital reduced by VaR99, 70% revenue, language barrier forced on |

---

## Why deterministic math, not LLM guessing

Tax numbers are facts, not opinions. This tool hard-codes verified 2026 Polish tax constants from official sources (ZUS.pl, podatki.gov.pl, biznes.gov.pl), cross-checked against two independent accounting platforms. Every PLN figure has a source.

**Caught during data verification:**

| Parameter | First search result | Verified (official) | Delta |
|---|---|---|---|
| VAT exemption threshold | 200,000 PLN | **240,000 PLN** (changed Jan 1, 2026) | −40,000 PLN |
| Health insurance base salary | ~9,420 PLN (noise) | **9,228.64 PLN** (Q4 2025 GUS) | ~200 PLN |

The LLM layer (optional, Phase 3) only interprets results — it never computes them.

---

## Tax model (Poland JDG, ryczałt IT, 2026)

**Ryczałt flat-rate tax:** 12% on gross revenue (PKWiU 62.01.1, 62.02.10.0, 58.29.1/2)

**Health insurance (składka zdrowotna):**

| Annual revenue | Monthly contribution |
|---|---|
| ≤ 60,000 PLN | 498.35 PLN |
| 60,001 – 300,000 PLN | 830.58 PLN |
| > 300,000 PLN | 1,495.04 PLN |

**ZUS social contributions (3 phases):**

| Phase | Months | Monthly | Basis |
|---|---|---|---|
| Ulga na start | 1–6 | 0.00 PLN | Exempt (new founders only) |
| Preferencyjny ZUS | 7–30 | 456.22 PLN | 30% of minimum wage |
| Pełny ZUS | 31+ | 1,926.98 PLN | 60% of projected average salary |

**VAT registration threshold:** 240,000 PLN/year (mandatory from 2026)

---

## Risk model

Three independent risk events per experience level, evaluated across all 2³ = 8 combinations:

- **Expected Loss (EL):** probability-weighted average penalty
- **VaR99:** the loss level not exceeded in 99% of scenarios (worst-case capital haircut)
- **ΔT (deltaT):** launch delay multiplier — exponential penalty for the triple-friction combo (no experience + language barrier + multiple partners)

The worst-case scenario deducts VaR99 from starting capital before simulating.

---

## Project structure

```
foundation-eu/
├── audit/
│   └── poland_jdg_audit.json       # 2-cycle verification report with sources
├── data/
│   └── poland_jdg_2026_config.json # Verified source of truth (all PLN hardcoded)
├── sql/
│   ├── 001_tax_matrices.sql        # tax_matrices table + Poland JDG seed
│   └── 002_friction_rules.sql      # friction_rules table (6 heuristics)
├── n8n/
│   ├── runway_calculator.js        # Standalone month-by-month simulation
│   ├── risk_model.js               # RiskModel class (bug-fixed, tested)
│   └── integrated_calculator.js   # Single n8n Code Node (both modules)
├── prompts/
│   └── stress_test_prompt.md       # Claude API system prompt (2 personas)
├── dashboard/
│   └── index.html                  # Self-contained web dashboard (no build step)
└── tests/
    └── synthetic_tests.js          # 40 tests, zero deps — node tests/synthetic_tests.js
```

---

## Quickstart

### 1. Run the dashboard (offline, no server needed)

```bash
# Open directly — offline mode runs full tax model in the browser
xdg-open dashboard/index.html

# Or serve locally (needed for n8n mode, avoids CORS)
python3 -m http.server 3333
# → http://localhost:3333
```

The dashboard has two modes: **offline** (full embedded calculator, no backend) and **n8n mode** (sends POST to your webhook URL).

### 2. Deploy to n8n

```bash
# The workflow is already deployed locally:
POST http://localhost:5678/webhook/foundation-stress-test

# Test request:
curl -X POST http://localhost:5678/webhook/foundation-stress-test \
  -H "Content-Type: application/json" \
  -d '{
    "capital": 50000,
    "runway_goal": 24,
    "experience": 0,
    "partners": 1,
    "estimated_revenue_monthly": 15000,
    "language": 1
  }'
```

To deploy to a fresh n8n: create a workflow with a **Webhook** trigger → paste `n8n/integrated_calculator.js` into a **Code Node** → add **Respond to Webhook**.

### 3. Seed the database (Supabase / PostgreSQL)

```bash
docker exec -i supabase-db psql -U postgres -d postgres < sql/001_tax_matrices.sql
docker exec -i supabase-db psql -U postgres -d postgres < sql/002_friction_rules.sql
```

### 4. Run tests

```bash
node tests/synthetic_tests.js
# → 40/40 tests passed
```

Tests cover: input validation, VaR correctness, EL correctness, BUG-001/002/004 regressions, monotonicity (ideal ≥ reality ≥ worst), real-world IT freelancer scenario.

---

## API response shape

```json
{
  "scenarios": {
    "ideal":   { "runway_months": 24, "survived": true, "final_cash": 300618 },
    "reality": { "runway_months": 24, "survived": true, "final_cash": 294254, "revenue_starts_month": 3 },
    "worst":   { "runway_months": 24, "survived": true, "final_cash": 177134, "capital_after_var99": 20000 }
  },
  "risk": {
    "ideal": 30.5, "reality": 28.1, "worst": 22.3,
    "metrics": {
      "expected_loss_pln": 4250,
      "var99_pln": 30000,
      "delta_t_months": 1.0,
      "worst_delta_t_months": 1.65
    }
  },
  "monthly_log": [...],
  "warnings": [
    { "code": "MULTI_FOUNDER_JDG_ILLEGAL", "severity": "HIGH", "message": "..." }
  ],
  "compliance": { "vat_registration_required": false, "vat_threshold_pln": 240000 },
  "summary": { "health_bracket": 2, "health_monthly_pln": 830.58, "effective_tax_rate_pct": 12 }
}
```

---

## Friction rules

Non-monetary risks modeled as costs and delays:

| Factor | Effect |
|---|---|
| No Polish language | +250 PLN/month (accountant) |
| Each co-founder | +500 PLN/month (legal coordination) |
| Co-founders + no experience | Launch delay ×1.3 |
| No prior business experience | +300 PLN/month (rookie mistakes) + 2-month revenue delay |
| Crossing VAT threshold | +150 PLN/month (VAT accounting overhead) |

---

## Compliance warnings generated

| Code | Severity | Trigger |
|---|---|---|
| `VAT_REGISTRATION_REQUIRED` | HIGH | Annual revenue ≥ 240,000 PLN |
| `HEALTH_BRACKET_3` | MEDIUM | Annual revenue > 300,000 PLN |
| `MULTI_FOUNDER_JDG_ILLEGAL` | HIGH | Partners > 2 (JDG cannot have official partners) |
| `TRIPLE_FRICTION` | HIGH | No experience + partners + language barrier |

---

## Roadmap

- [x] Poland JDG 2026 (ryczałt IT) — **done**
- [x] Risk model (VaR99, EL, deltaT) — **done**
- [x] Self-contained dashboard — **done**
- [x] n8n workflow deployment — **done**
- [x] 40 synthetic tests — **done**
- [ ] Claude API LLM interpretation layer (Phase 3)
- [ ] Save results to Supabase (stress-test history)
- [ ] Mały ZUS Plus (36 months within 60-month window)
- [ ] Czech Republic (s.r.o. / OSVČ)
- [ ] Germany (Einzelunternehmen / UG)
- [ ] Estonia (OÜ — e-Residency path)
- [ ] Lithuania (MB — Mažoji bendrija)
- [ ] Multi-jurisdiction comparison view

---

## Limitations (PoC scope)

- Poland only (JDG + ryczałt tax scheme). Other tax schemes (skala podatkowa, liniowy) not modeled.
- Revenue is assumed flat month-over-month. No growth curves.
- Mały ZUS Plus not implemented (flagged in config).
- No persistence — results are not stored unless you add a Supabase write node.
- Friction rules are heuristic estimates, not legal advice.

---

## Data sources

All Polish tax figures verified against official government sources:

| Source | Type | Used for |
|---|---|---|
| [biznes.gov.pl](https://biznes.gov.pl) | Official government | JDG structure, VAT 2026 changes |
| [zus.pl](https://zus.pl) | Official government | ZUS contribution amounts |
| [podatki.gov.pl](https://podatki.gov.pl) | Official government | Ryczałt rates, PKWiU codes |
| [inFakt.pl](https://infakt.pl) | Accounting platform | Cross-verification |
| [Symfonia.pl](https://symfonia.pl) | Accounting platform | Cross-verification |
