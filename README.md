# StockPilot AI

**Multi-Agent Inventory Intelligence and Budget-Aware Replenishment System**

![Python](https://img.shields.io/badge/Python-3.10+-blue)
![Streamlit](https://img.shields.io/badge/Streamlit-Dashboard-red)
![pandas](https://img.shields.io/badge/pandas-Data-150458)
![Plotly](https://img.shields.io/badge/Plotly-Charts-3F4F75)
![pytest](https://img.shields.io/badge/tests-25_passing-brightgreen)

StockPilot AI tells a retail store **what to reorder, how much, and what fits the budget**. Four
specialized agents analyze stock, flag stockout risk, build a budget-constrained purchase plan and
then **independently re-check that plan** before it is approved. A Streamlit dashboard shows every
step, from risk levels to the full agent execution trace.

The agents are **deterministic and rule-based**, so every recommendation can be traced back to a
formula. There is no black box between the data and the decision.

**Live app (runs in your browser):** https://karmanya-singh30.github.io/StockPilot-AI/ · **Code:** https://github.com/Karmanya-Singh30/StockPilot-AI

The live app is this repository's Streamlit code running client-side with [stlite](https://github.com/whitphx/stlite) (Python compiled to WebAssembly), served from the `gh-pages` branch. The first load downloads the runtime and takes about 20–60 seconds.

![StockPilot AI command center after a run](docs/screenshots/stock_health.png)

> **Academic prototype.** StockPilot AI proposes purchase plans; it never places orders. Every
> recommendation needs human approval. The built-in dataset is synthetic.

---

## Contents
- [Quick start](#quick-start)
- [Screenshots](#screenshots)
- [Features](#features)
- [System architecture](#system-architecture)
- [The agents](#the-agents)
- [Planning logic](#planning-logic)
- [Setup](#setup)
- [Using the dashboard](#using-the-dashboard)
- [Results](#results)
- [Testing](#testing)
- [Limitations](#limitations)
- [Project structure](#project-structure)
- [Future scope](#future-scope)
- [SDG contribution](#sdg-contribution)
- [Author](#author)

## Quick start
```bash
python -m venv .venv
# activate it (see Setup), then:
pip install -r requirements.txt
python -m pytest -q        # 25 tests
streamlit run app.py       # opens with a built-in demo dataset
```

## Screenshots
All screenshots use the built-in demo dataset (25 products, ₹10,000 budget). They were taken on an earlier version of the dashboard; the current app has the same four pages, with top navigation and bar charts.

| Command center, before the agents run | Inventory Explorer |
|---|---|
| ![Command center](docs/screenshots/command_center.png) | ![Inventory Explorer](docs/screenshots/inventory_explorer.png) |
| **Replenishment plan: ₹9,972.10 of ₹10,000 approved** | **Critic validation: 2 passed, 2 warnings, 0 errors** |
| ![Replenishment](docs/screenshots/replenishment.png) | ![Critic validation](docs/screenshots/validation.png) |
| **Agent activity: workflow state and event counts** | **Agent execution trace** |
| ![Agent activity](docs/screenshots/agent_activity.png) | ![Agent trace](docs/screenshots/agent_trace.png) |

## Features
| Implemented | Not implemented (out of scope) |
|---|---|
| Stockout risk levels: Out of stock, Critical, High, Medium, Low, each with a plain-English reason | Demand forecasting, seasonality or promotions |
| Order quantities from demand, lead time, coverage days and supplier MOQ, with safety stock in the reorder point | Live connection to a POS or inventory system |
| Budget allocation that funds the highest-risk products first | Placing orders with suppliers |
| Independent Critic that recomputes reorder points, targets, line costs and the budget total, and rejects a bad plan | User accounts or a database |
| Bounded revision loop (default 2 retries) when validation fails | LLM-based reasoning (agents are rule-based by design) |
| CSV import with schema validation; CSV export of inventory, analysis, plan and log | |
| Full execution trace of every agent step | |
| Light and dark "Stockroom ledger" theme | |

## System architecture

```mermaid
flowchart LR
    A[Inventory CSV<br/>or synthetic demo data] --> B[validate_inventory<br/>schema + value checks]
    B --> P[Planner Agent<br/>T1 validate → T2 analyze → T3 plan → T4 verify]
    P --> C[Inventory Analyst<br/>demand, days of stock,<br/>reorder point, risk level]
    C --> D[Replenishment Agent<br/>order quantities,<br/>budget allocation by risk]
    D --> E{Critic Agent<br/>recompute reorder points,<br/>costs and budget}
    E -->|FAIL, retries left| D
    E -->|PASS / WARNING| F[(Validated purchase plan)]
    E -->|FAIL after retries| G[(Rejected plan)]
    F --> H[Streamlit dashboard<br/>4 pages + CSV exports]
    G --> H
    W[orchestration/workflow.py] -. logs every step .-> L[(Execution trace)]
    L --> H
```

`orchestration/workflow.py` runs the agents in order, logs every event and handles the bounded
revision loop. The dashboard only displays what the workflow returns.

## The agents
| Agent | File | Responsibility |
|---|---|---|
| Planner | `agents/planner.py` | Builds a 4-task plan with dependencies and tracks each task's status |
| Inventory Analyst | `agents/inventory_analyst.py` | Calculates daily demand, days of stock and reorder point; assigns a risk level and reason |
| Replenishment | `agents/replenishment.py` | Calculates order quantities (respecting MOQ) and allocates the budget by risk priority |
| Critic / Validator | `agents/critic.py` | Independently recomputes reorder points, targets and costs; checks MOQ, duplicates and the budget |

### Risk rules
| Risk level | Condition |
|---|---|
| Out of stock | No stock while demand is positive |
| Critical | Days of stock left is shorter than the supplier lead time |
| High | Stock is at or below the reorder point |
| Medium | Days of stock is within 2 days of the lead time |
| Low | Everything else |

### Critic checks
- Product IDs are unique
- Approved quantities are whole, non-negative numbers
- Reorder point and target stock match an independent recomputation
- Each line cost equals quantity × unit cost, to the paisa
- No approved order is below the supplier's minimum order quantity
- The total approved cost is within the budget

Hard failures reject the plan. Partial approvals (approved quantity below suggested) are
reported as warnings.

## Planning logic
```
Average daily demand  = units sold ÷ sales period (days)
Days of stock         = current stock ÷ daily demand
Reorder point         = daily demand × lead time + safety stock
Target stock          = daily demand × (lead time + target coverage days)
Suggested order qty   = ceil(max(0, target stock − current stock)), raised to the MOQ if needed
Line cost             = order qty × unit cost
```
Safety stock is counted once, in the reorder point, not again in the target. All money is
handled with Python `Decimal` (rounded half-up to 2 places) so budget totals never drift.

## Setup

### 1. Python and virtual environment
Python **3.10 or newer** is required.

**Windows (PowerShell)**
```powershell
git clone https://github.com/Karmanya-Singh30/StockPilot-AI.git
cd StockPilot-AI
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```
If PowerShell refuses to run `Activate.ps1`, run
`Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` once and answer `Y`.

**macOS / Linux**
```bash
git clone https://github.com/Karmanya-Singh30/StockPilot-AI.git
cd StockPilot-AI
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

### 2. Run the dashboard
```bash
streamlit run app.py
```
Open the local URL Streamlit prints (usually http://localhost:8501).

### 3. Use your own data (optional)
Upload a CSV from the sidebar. Required columns:

| Column | Meaning |
|---|---|
| `product_id`, `product_name`, `category` | Identity |
| `current_stock` | Units on hand |
| `units_sold`, `sales_period_days` | Recent sales history |
| `unit_cost` | Purchase price per unit (₹) |
| `supplier_lead_time_days` | Days from order to delivery |
| `safety_stock` | Buffer units |
| `target_coverage_days` | Extra days of demand to cover after delivery |
| `minimum_order_quantity` | Supplier MOQ (0 for none) |

See [`data/sample_inventory.csv`](data/sample_inventory.csv) for an example.

## Using the dashboard
| Page | Contents |
|---|---|
| Command center | Products, units and inventory value; risk distribution and category charts |
| Inventory explorer | Search, filter and export the current product dataset |
| Replenishment | Budget, approved cost and remaining budget; the purchase plan; Critic checks, warnings and errors |
| Agent activity | Revision attempts, event counts and the full execution trace (downloadable) |

**Example workflow:** set the purchase budget in the sidebar → click **Run agents** → open
*Replenishment* to review the plan and the Critic's verdict → export the plan as CSV.

## Results
Demo run on the built-in synthetic dataset (seed 42) with the default ₹10,000 budget. Reproduce it
by running the app and clicking **Run agents**.

| Measure | Value |
|---|---|
| Products / categories | 25 / 5 |
| Units on hand | 2,192 |
| Risk levels | 1 out of stock, 5 critical, 3 high, 1 medium, 15 low |
| Plan status | Validated |
| Approved cost | ₹9,972.10 of ₹10,000 (₹27.90 left) |
| Allocation | 1 approved, 2 partially approved, 7 deferred for budget, 15 not required |
| Critic | 2 checks passed, 2 warnings (partial approvals), 0 errors |

These numbers describe one synthetic-data run. They are not a measure of real-world forecasting
accuracy or savings. The full write-up is in
[`docs/StockPilot_AI_Project_Report.docx`](docs/StockPilot_AI_Project_Report.docx).

## Testing
```bash
python -m pytest -v
```
25 tests across 5 files:

| File | Covers |
|---|---|
| `test_calculations.py` | Demand, stock cover, reorder point, target, MOQ, line cost, invalid inputs |
| `test_inventory_analyst.py` | Output columns, zero-demand handling, out-of-stock classification |
| `test_replenishment.py` | Budget is respected, approved quantities, zero budget |
| `test_critic.py` | Accepts a correct plan, rejects wrong costs and negative quantities |
| `test_workflow.py` | End-to-end run, invalid inventory and budget, bounded retries |

## Limitations
- Demand is a simple average over the sales period: no seasonality, trends or promotions.
- The built-in dataset is synthetic and may not reflect real retail demand.
- Budget allocation is greedy by risk level; it does not optimise for value or margin.
- The revision loop re-runs the same deterministic planner, so a plan that fails once will fail
  again. It exists as a safety bound, not a repair strategy.
- Data lives in the Streamlit session; there is no database or history.

## Project structure
```
StockPilot-AI/
├── app.py                     # Streamlit dashboard (4 pages)
├── agents/
│   ├── planner.py             # task plan and status tracking
│   ├── inventory_analyst.py   # demand, cover, reorder point, risk
│   ├── replenishment.py       # order quantities and budget allocation
│   └── critic.py              # independent plan validation
├── orchestration/
│   └── workflow.py            # runs agents, logs events, revision loop
├── utils/
│   ├── calculations.py        # inventory formulas and Decimal money
│   └── validation.py          # CSV schema and value checks
├── data/
│   ├── synthetic_data.py      # seeded demo dataset generator
│   └── sample_inventory.csv
├── tests/                     # 25 pytest tests
├── docs/                      # project report
└── .streamlit/config.toml     # "Stockroom ledger" light/dark theme
```

## Future scope
Demand forecasting with seasonality; supplier reliability scoring; value- or margin-aware budget
optimisation; persistent storage and history; integration with a real inventory system; a hosted
demo.

## SDG contribution
- **SDG 9: Industry, Innovation and Infrastructure:** explores decision-support tooling for small
  retailers.
- **SDG 12: Responsible Consumption and Production:** budget-aware, risk-first ordering can
  reduce both stockouts and over-ordering.

These are potential contributions of an academic prototype, not measured impacts.

## Author
**Karmanya Singh** · B.Tech Artificial Intelligence and Machine Learning, Symbiosis Institute of
Technology, Pune · [GitHub](https://github.com/Karmanya-Singh30)
