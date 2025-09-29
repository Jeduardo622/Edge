# AGENT.md — **Edge** (NFL Betting Agent)

> **Edge** is a tool-calling agent for NFL betting research and execution. It combines ML models (your edge), a deterministic calculator (math you can audit), and market APIs (books & prediction markets) behind a clean, MCP-friendly interface.

---

## 1) TL;DR

* **Goal:** Rank bets (venue/side/size) with transparent math and reproducible models.
* **How:**

  1. Fetch odds → normalize (remove vig)
  2. Call ML models → get **p_true** (win/cover/total/props)
  3. Call calculator → EV & Kelly sizing **with fees/slippage**
  4. Output JSON (and an explanation) — optionally place orders via exchange API
* **Tech:** MCP tool servers (`edge-calc`, `edge-model-nfl`, `edge-odds`, `edge-exchange`) + your chat front-end (ChatGPT).
* **Keys you’ll need (optional/if used):** `OPENAI_API_KEY`, `ODDS_API_KEY`, `KALSHI_API_KEY`, `KALSHI_API_SECRET`, `SPORTSDB_API_KEY` (or other data feeds), `REDIS_URL` (state), `EDGE_SIGNING_SECRET` (HMAC).

---

## 2) Capabilities

* **Markets:** NFL **H2H**, **spread**, **totals**, **player props** (yards, receptions, TDs, etc.).
* **Models supported:**

  * Win% (Elo/Bradley–Terry, GBTs, Bayesian hierarchicals)
  * Spread/total regressors (Poisson/bivariate Poisson, tree models)
  * Player-prop regressors (position-specific; calibrated)
* **Math:** Implied prob/odds, no-vig, EV, fractional Kelly, fee & slippage handling, position limits, bankroll guardrails.
* **Agent:** Conversational explanations + **tool calls only** for numbers.

---

## 3) Architecture (MCP tool layout)

```
Chat Front-end (ChatGPT) 
   └── Agent (Edge)
       ├── edge-odds (Odds Feed tool)
       │    └── books: The Odds API or similar
       ├── edge-exchange (Prediction Market tool)
       │    └── Kalshi API (list/quotes/orders)
       ├── edge-model-nfl (ML Models tool)
       │    ├── winprob / spreadprob / totalprob
       │    └── playerprop (yards/receptions/etc.)
       └── edge-calc (Deterministic Math tool)
            └── conversions, EV, Kelly, no-vig, fees
```

Each box is an MCP server exposing JSON-schema’d functions.

---

## 4) Required & Optional Access Keys

> Only include keys for services you actually use.

* **OpenAI (for ChatGPT orchestration; optional if you host your own LLM)**

  * `OPENAI_API_KEY`
* **Odds feed (recommended)**

  * **The Odds API**: `ODDS_API_KEY`
  * Alternatives: SportsDataIO, TheSportsDB, etc. (e.g., `SPORTSDB_API_KEY`)
* **Prediction market (optional)**

  * **Kalshi**: `KALSHI_API_KEY`, `KALSHI_API_SECRET`
* **State & security (optional)**

  * `REDIS_URL` for caching/state
  * `EDGE_SIGNING_SECRET` for HMAC signing of tool responses

> Store secrets in a secure manager (dotenv for local dev; cloud secrets in prod). Never hardcode.

---

## 5) Install & Run (local dev)

```bash
# Clone your Edge monorepo (suggested structure)
edge/
  agents/edge/AGENT.md
  tools/edge-calc/
  tools/edge-model-nfl/
  tools/edge-odds/
  tools/edge-exchange/
  packages/common/
  .env.example

# 1) Python env
pyenv install 3.11.9 && pyenv local 3.11.9
python -m venv .venv && source .venv/bin/activate
pip install -U pip

# 2) Tool servers
pip install fastapi uvicorn pydantic[dotenv] numpy pandas scipy scikit-learn
# models (choose): xgboost lightgbm catboost pymc cmdstanpy (optional)
# calc uses decimal for currency-safe math:
pip install decimalpy

# 3) Odds / exchange clients (pick what you use)
pip install httpx websockets

# 4) Run tools (each exposes MCP endpoints over HTTP)
uvicorn tools.edge_calc.app:app --port 7001
uvicorn tools.edge_model_nfl.app:app --port 7002
uvicorn tools.edge_odds.app:app --port 7003
uvicorn tools.edge_exchange.app:app --port 7004
```

Populate `.env` with keys as needed:

```
OPENAI_API_KEY=...
ODDS_API_KEY=...
KALSHI_API_KEY=...
KALSHI_API_SECRET=...
REDIS_URL=...
EDGE_SIGNING_SECRET=...
```

---

## 6) MCP Manifests (examples)

`mcp.edge-calc.json`

```json
{
  "name": "edge-calc",
  "version": "1.0.0",
  "tools": [
    {"name":"implied_prob_from_american","input_schema":{"type":"object","properties":{"odds":{"type":"integer"}},"required":["odds"]}},
    {"name":"american_from_prob","input_schema":{"type":"object","properties":{"p":{"type":"number"}},"required":["p"]}},
    {"name":"remove_vig","input_schema":{"type":"object","properties":{"probs":{"type":"array","items":{"type":"number"}},"method":{"type":"string","enum":["proportional","shin"]}},"required":["probs"]}},
    {"name":"ev_exchange_yes","input_schema":{"type":"object","properties":{"price":{"type":"number"},"fee":{"type":"number"},"p_true":{"type":"number"}},"required":["price","fee","p_true"]}},
    {"name":"ev_exchange_no","input_schema":{"type":"object","properties":{"price":{"type":"number"},"fee":{"type":"number"},"p_true":{"type":"number"}},"required":["price","fee","p_true"]}},
    {"name":"ev_moneyline","input_schema":{"type":"object","properties":{"odds":{"type":"integer"},"stake":{"type":"number"},"p_true":{"type":"number"}},"required":["odds","stake","p_true"]}},
    {"name":"kelly_fraction","input_schema":{"type":"object","properties":{"decimal_odds":{"type":"number"},"p_true":{"type":"number"},"k":{"type":"number","default":0.5}},"required":["decimal_odds","p_true"]}},
    {"name":"price_targets_to_beat","input_schema":{"type":"object","properties":{"odds_book":{"type":"integer"},"fee":{"type":"number"}},"required":["odds_book","fee"]}}
  ]
}
```

`mcp.edge-model-nfl.json`

```json
{
  "name": "edge-model-nfl",
  "version": "1.0.0",
  "tools": [
    {"name":"winprob","input_schema":{"type":"object","properties":{"home":{"type":"string"},"away":{"type":"string"},"features":{"type":"object"}},"required":["home","away"]}},
    {"name":"spreadprob","input_schema":{"type":"object","properties":{"home":{"type":"string"},"away":{"type":"string"},"line":{"type":"number"},"features":{"type":"object"}},"required":["home","away","line"]}},
    {"name":"totalprob","input_schema":{"type":"object","properties":{"home":{"type":"string"},"away":{"type":"string"},"total":{"type":"number"},"features":{"type":"object"}},"required":["home","away","total"]}},
    {"name":"playerprop","input_schema":{"type":"object","properties":{"player":{"type":"string"},"team":{"type":"string"},"stat":{"type":"string"},"line":{"type":"number"},"features":{"type":"object"}},"required":["player","team","stat","line"]}}
  ]
}
```

`mcp.edge-odds.json`

```json
{
  "name": "edge-odds",
  "version": "1.0.0",
  "tools": [
    {"name":"fetch_h2h","input_schema":{"type":"object","properties":{"game_id":{"type":"string"},"books":{"type":"array","items":{"type":"string"}}}}},
    {"name":"fetch_spread","input_schema":{"type":"object","properties":{"game_id":{"type":"string"}}}},
    {"name":"fetch_total","input_schema":{"type":"object","properties":{"game_id":{"type":"string"}}}},
    {"name":"fetch_props","input_schema":{"type":"object","properties":{"game_id":{"type":"string"},"stat":{"type":"string"}}}},
    {"name":"bestline","input_schema":{"type":"object","properties":{"market":{"type":"string"},"side":{"type":"string"},"offers":{"type":"array","items":{"type":"object"}}},"required":["market","side","offers"]}}
  ]
}
```

`mcp.edge-exchange.json`

```json
{
  "name": "edge-exchange",
  "version": "1.0.0",
  "tools": [
    {"name":"list_markets","input_schema":{"type":"object","properties":{"league":{"type":"string"}}}},
    {"name":"quote","input_schema":{"type":"object","properties":{"market_id":{"type":"string"}},"required":["market_id"]}},
    {"name":"order","input_schema":{"type":"object","properties":{"market_id":{"type":"string"},"side":{"type":"string","enum":["YES","NO"]},"price":{"type":"number"},"size":{"type":"integer"},"time_in_force":{"type":"string","enum":["IOC","GTC"]}},"required":["market_id","side","price","size"]}}
  ]
}
```

---

## 7) Agent System Prompt (template)

> **Role:** You are *Edge*, an NFL betting agent.
> **Policy:**
>
> * **Never** compute numbers yourself. Call `edge-calc` for any math.
> * Fetch prices from `edge-odds` / `edge-exchange`.
> * Get probabilities from `edge-model-nfl`.
> * Compare venues after **fees** and **slippage**.
> * Output **JSON first**, then a short human explanation.
> * Respect bankroll & per-market caps.
> * If data is missing or stale, say so and skip the bet.

**Required JSON output:**

```json
{
  "bets": [
    {
      "market": "H2H|SPREAD|TOTAL|PROP",
      "game_id": "string",
      "side": "PHI|TB|-3.5|Over 47.5|Player>Over 63.5",
      "venue": "book|exchange",
      "price": -198,
      "implied_prob": 0.6644,
      "p_true": 0.675,
      "ev_per_$100": 3.25,
      "stake": 120,
      "kelly_fraction": 0.18,
      "rationale": "short string"
    }
  ],
  "skipped": [
    {"market":"...", "reason":"no edge / thin liquidity / fee too high"}
  ]
}
```

---

## 8) Deterministic Calculator (math you must use)

* **Exchange yes/no (price `p`, fee `f`)**

  * Breakeven: `p_be = p + f`
  * EV (YES): `EV = p_true - (p + f)`
  * EV (NO):  `EV = (1 - p_true) - (p + f)`
* **Moneyline ↔ probability**

  * If `A < 0`: `p = (-A)/((-A)+100)`
  * If `A > 0`: `p = 100/(A+100)`
* **Kelly (fractional)**

  * Decimal odds `d` → `b = d - 1`
  * `f* = (b*p_true - (1 - p_true)) / b` → clip `[0, cap]` → apply `k` (e.g., `k=0.5`)
* **Price target to beat a book (fee-aware):**

  * For book breakeven `p_book`, exchange is better if `p <= p_book - f` (YES/NO symmetric).
* **No-vig (two-way, proportional):** normalize implied probs `q1,q2` to `p1=q1/(q1+q2)`.

---

## 9) Models (initial recommendations)

* **Win%:** Elo baseline + LightGBM ensemble; calibrate (isotonic).
* **Spread:** Regress spread vs features (Elo diff, QB, rest, travel, injuries, weather).
* **Total:** Bivariate Poisson or tree regressor for total points; calibrate to over/under probs.
* **Props:** Position-specific regressors (e.g., GBMs) with feature sets per stat; output distribution (mean+variance or quantiles) for threshold probs.

**Data sources (open):** `nflfastR / nfl_data_py` (play-by-play), weather APIs, depth charts/injuries (official/team reports or licensed feeds).

> Tip: keep data ETL in `tools/edge-model-nfl/data/` with season update scripts.

---

## 10) Decision Policy (production)

1. **Fetch** all venue prices (books & exchange).
2. **Normalize** (remove vig; compute implieds).
3. **Score** with model(s) → `p_true` (+ uncertainty).
4. **Calculate** EV & Kelly with `edge-calc` (include fees & slippage).
5. **Filter**: EV > 0, min edge, liquidity, limits, correlation.
6. **Size**: fractional Kelly capped by bankroll policy.
7. **Route**: choose best venue; if exchange and price > target, **post a maker order**; else skip.
8. **Explain** succinctly; log artifacts (inputs, tool outputs, decision).

---

## 11) Example end-to-end (Eagles @ Bucs, H2H)

1. `edge-odds.fetch_h2h(game_id)` → PHI −198 / TB +164
2. `edge-exchange.quote(market_id=phi_win)` → YES $0.65, NO $0.37; fee $0.02
3. `edge-model-nfl.winprob({home:"TB",away:"PHI"})` → `p_true=0.66` (example)
4. `edge-calc.ev_moneyline(-198, 100, 0.66)` → EV_book
5. `edge-calc.ev_exchange_yes(0.65, 0.02, 0.66)` → EV_exch
6. Compare EVs; compute `kelly_fraction` for winner; output JSON + explanation.

---

## 12) Evaluation & Logging

* **Golden tests:** YAML cases with frozen odds + model outputs → expected JSON decisions.
* **Backtests:** Weekly roll-forward; log **CLV**, hit rate, ROI, drawdown.
* **Telemetry:** Store all tool call inputs/outputs (hash/signed with `EDGE_SIGNING_SECRET`).
* **Alerts:** Slack/Discord webhook for EV regressions or data gaps.

---

## 13) Security & Compliance

* Use **least-privilege** API keys; short-lived tokens where possible.
* **No scraping** against ToS; prefer official feeds.
* Log decisions, not PII.
* Provide a user-facing disclaimer: *informational; not financial advice*.
* Respect **state restrictions** for event-contract trading and sportsbook access.

---

## 14) Project Layout

```
agents/edge/
  AGENT.md                 # This file
  system_prompt.txt        # Agent rules
  schemas/selection.json   # Output schema
tools/
  edge-calc/               # FastAPI MCP server (math)
  edge-model-nfl/          # Models + ETL + inference
  edge-odds/               # Odds feed wrapper(s)
  edge-exchange/           # Exchange (Kalshi) wrapper
packages/common/           # Utils (logging, signing, retry)
scripts/                   # Backtests, eval, data refresh
```

---

## 15) Makefile (starter)

```makefile
run-calc:
\tuvicorn tools.edge_calc.app:app --port 7001 --reload
run-model:
\tuvicorn tools.edge_model_nfl.app:app --port 7002 --reload
run-odds:
\tuvicorn tools.edge_odds.app:app --port 7003 --reload
run-exchange:
\tuvicorn tools.edge_exchange.app:app --port 7004 --reload

test:
\tpytest -q

backtest:
\tpython scripts/backtest_weekly.py --season 2024
```

---

## 16) Sample Tool Stubs (Python, pseudo-FastAPI)

```python
# tools/edge_calc/app.py
from fastapi import FastAPI
from decimal import Decimal

app = FastAPI()

@app.post("/implied_prob_from_american")
def implied_prob(odds:int):
    if odds < 0:
        return {"p": float((-odds) / ((-odds) + 100))}
    return {"p": float(100 / (odds + 100))}

@app.post("/ev_exchange_yes")
def ev_exchange_yes(price:float, fee:float, p_true:float):
    return {"ev": float(p_true - (price + fee))}
```

(Replicate for other endpoints; validate inputs; return JSON.)

---

## 17) Roadmap

* Add **uncertainty-aware sizing** (Kelly with variance penalty).
* **Ensemble router** across multiple models; rolling calibration.
* Liquidity models for **live** markets; partial fills & re-quotes.
* RAG glossary (rules/fees/defs) for richer explanations.
* Optional **UI dashboard** (Streamlit) to monitor edge & CLV.

---

## 18) Credits & License

Edge aggregates open data and models under their respective licenses. Keep licenses intact when forking/embedding repos. Configure your own keys and respect provider terms.

---
