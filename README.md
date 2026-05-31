# Black-Scholes Pricer

[English](README.md) | [繁體中文](README.zh-TW.md)

Black-Scholes Pricer is an interactive financial engineering risk analysis tool
built with Python and Streamlit.

It implements European call / put pricing, implied volatility solving, analytic
Greeks, scenario analysis, first-order Greek bridge decomposition, payoff / value
curves, option value surfaces, and FIFO trade-based PnL tooling in a tested
`src/`-layout Python package.

The goal is not to build a trading system. The goal is to show how a financial
model can be implemented as a reusable, validated, and interactive risk tool.

---

## Portfolio Snapshot

| Area                  | What This Project Demonstrates                                               |
| --------------------- | ---------------------------------------------------------------------------- |
| Financial engineering | Black-Scholes pricing, implied volatility, Greeks, payoff / value analysis   |
| Risk analysis         | Scenario repricing, Greek bridge decomposition, value surfaces, PnL heatmaps |
| Software engineering  | `src/` package layout, CLI entrypoint, validation layer, tests               |
| Product thinking      | Streamlit interface for fast single-option risk intuition                    |
| Data / persistence    | SQLite-backed run history and FIFO trade-based PnL workflows                 |
| Presentation          | Live demo app suitable for portfolio and interview discussion                |

---

## What Problem This Solves

Many option-pricing side projects stop at a single Black-Scholes formula.

This project extends the model into a practical risk analysis workflow:

1. Validate option inputs before pricing.
2. Price European calls and puts.
3. Solve implied volatility from market option prices.
4. Compute analytic Greeks with explicit market conventions.
5. Run selected-option scenario analysis.
6. Decompose scenario repricing into first-order Greek effects and residual.
7. Visualize payoff, theoretical value, and value surfaces.
8. Inspect long / short PnL and FIFO trade-based realized / unrealized PnL.

The project demonstrates the ability to turn a quantitative finance formula into
a maintainable software tool with reusable domain logic, UI workflows, CLI access,
persistence, and automated tests.

---

## Live Demo

[Open the Streamlit app](https://anderson930420-bs-pricer.streamlit.app/)

The live demo supports:

* Black-Scholes call and put pricing
* single-option implied volatility solving
* call / put Greeks
* selected-option scenario analysis
* Greek bridge decomposition
* payoff and theoretical value curves
* spot / volatility value surfaces
* PnL heatmaps
* FIFO trade-based PnL inspection

---

## System Overview

```text
Option Inputs
  → Input Validation
  → Black-Scholes Pricing Core
  → Greeks / Implied Volatility / Scenario Engine
  → Curves / Surfaces / PnL Workflows
  → Streamlit App + CLI
  → Optional SQLite Persistence
```

The project separates scalar model math from application workflows. Pricing,
Greeks, implied volatility, scenarios, surfaces, portfolio PnL, CLI behavior, and
UI rendering live in separate modules so the model can be tested independently
from the interface.

---

## Architecture Diagram

```mermaid
flowchart TD
    A[Option Inputs] --> B[Validation Layer]

    B --> C[Black-Scholes Pricing Core]
    C --> D[Call / Put Prices]
    C --> E[Analytic Greeks]
    C --> F[Implied Volatility Solver]

    E --> G[Scenario Analysis]
    G --> H[Greek Bridge Decomposition]

    C --> I[Payoff / Value Curves]
    C --> J[Spot / Volatility Surfaces]
    J --> K[Price / PnL Heatmaps]

    B --> L[FIFO Trade PnL Workflow]
    L --> M[Realized / Unrealized PnL]

    D --> N[Streamlit App]
    E --> N
    F --> N
    H --> N
    I --> N
    K --> N
    M --> N

    D --> O[CLI]
    O --> P[SQLite Persistence]
```

---

## Current Capabilities

* European Black-Scholes call and put pricing
* single-option implied volatility solver
* no-arbitrage price-bound validation for implied volatility
* analytic Greeks:

  * delta
  * gamma
  * vega
  * market-convention theta
  * rho
* UI risk-unit conversions:

  * daily theta = `theta / 365`
  * vega per volatility point = `vega * 0.01`
  * rho per rate point = `rho * 0.01`
* selected-option scenario analysis for long call / long put
* scenario presets for spot, volatility, time, and rate shifts
* first-order Greek bridge decomposition
* residual repricing effect calculation
* payoff and theoretical value curves
* option value surfaces over spot and volatility
* Price / PnL heatmap toggle
* long / short position handling in PnL mode
* FIFO trade-based realized and unrealized PnL panel
* lightweight CLI for pricing and run history
* SQLite persistence for pricing runs
* Streamlit deployment entrypoint via `streamlit_app.py`

---

## Evidence of Engineering Quality

Recommended validation command:

```bash
python3 -m pytest
```

The test suite covers:

* scalar Black-Scholes helpers
* pricing behavior
* input validation policy
* implied volatility solving
* Greek conventions and checked API behavior
* scenario transformations
* Greek bridge decomposition
* value surface generation
* FIFO portfolio logic
* SQLite repository behavior
* pricing service flows
* CLI smoke tests
* Streamlit app import smoke coverage

---

## Boundaries

This project intentionally does **not** claim to be:

* a live trading system
* an options trading bot
* a broker integration layer
* a full volatility surface calibration engine
* a multi-asset portfolio risk platform
* a replacement for professional derivatives risk systems

The current model is a no-dividend European Black-Scholes implementation. It is
best understood as a compact financial engineering and software design portfolio
project, not as production trading infrastructure.

---

## Portfolio Context

Black-Scholes Pricer is the financial engineering model implementation project
in my portfolio.

```text
bs_pricer
  → demonstrates option pricing, Greeks, scenario analysis, and risk-tool UI design

AlphaForge
  → demonstrates ML-oriented quantitative research validation and artifact reporting

SignalForge
  → demonstrates standardized signal-generation artifacts for AlphaForge

agent-taskflow
  → demonstrates human-gated automation, validation, and proof-of-work workflows
```

Together, these projects show a broader direction:

> building reproducible quantitative and financial engineering tools with clear
> model boundaries, testable workflows, and reviewable outputs.

---

## App Usage

Launch the app from the repository root:

```bash
streamlit run streamlit_app.py
```

The sidebar controls the base option inputs:

- spot price
- strike price
- time to maturity
- volatility
- risk-free rate
- selected option type for scenario analysis
- surface grid settings
- heatmap mode settings

### Price & Greeks Tab

The Price & Greeks tab shows current call and put prices plus call/put Greek values.

Greeks use these conventions:

- delta is `dV/dS`
- gamma is `d2V/dS2`
- vega is `dV/dsigma`, where volatility is a decimal such as `0.20`
- theta is market-convention theta, `-dV/dT`
- rho is `dV/dr`, where rate is a decimal such as `0.05`

The UI also shows daily theta, vega per volatility point, and rho per rate point. If time to expiry is zero or volatility is zero, prices remain available but analytic Greeks are shown as unavailable.

### Implied Volatility Tab

The Implied Volatility tab uses the current base spot, strike, time to maturity, and risk-free rate inputs. Select call or put, enter a market option price, and the app solves the volatility that reproduces that price under the same Black-Scholes model.

The tab shows:

- implied volatility as a percentage
- model price at solved volatility
- price error
- solver iterations
- valid price range for the selected option

The solver validates no-arbitrage price bounds and rejects expiry because implied volatility is undefined when option value no longer depends uniquely on volatility.

### Scenario Analysis Tab

The Scenario Analysis tab follows the selected option type from the sidebar and clearly displays the analyzed option, such as `Long Call` or `Long Put`.

For each preset scenario, the tab shows:

- base price
- changed inputs with before and after values
- scenario price
- actual repricing change
- first-order approximate change
- bridge table with delta, vega, theta, rho, first-order approximation, actual repricing change, and residual

The bridge uses base-case Greeks. Vega and rho shifts are converted from points to decimal units before applying the bridge. The residual captures the portion of repricing not explained by first-order Greeks, including nonlinear effects such as gamma.

### Payoff & Value Curves Tab

The Payoff & Value Curves tab follows the current base option inputs and lets you inspect a selected call or put across a spot-price range.

The chart shows:

- payoff at expiration
- current theoretical Black-Scholes value
- curve data with intrinsic value and time value

Time value is displayed as the difference between theoretical value and intrinsic value before expiry.

### Surfaces Tab

The Surfaces tab renders call and put heatmaps across a spot/volatility grid.

Price mode shows option value magnitude:

- call heatmap uses a blue sequential palette
- put heatmap uses an orange sequential palette

PnL mode reuses the same value surface and applies:

```text
PnL = (current option value - entry price) * quantity
```

with position direction applied as:

- `Long` = positive exposure to price changes
- `Short` = sign-inverted PnL

### FIFO PnL Workflow

The FIFO PnL workflow is available in the Surfaces tab. Paste a JSON list of trades to inspect:

- realized PnL
- unrealized PnL
- total net PnL
- remaining FIFO lots

The mark price can be the current call value, current put value, or a custom mark.

Example JSON input:

```json
[
  {
    "instrument_id": "AAPL",
    "ts_utc": "2026-01-01T00:00:00Z",
    "side": "BUY",
    "qty": 1.0,
    "price": 90.0,
    "fees": 0.0
  },
  {
    "instrument_id": "AAPL",
    "ts_utc": "2026-01-02T00:00:00Z",
    "side": "SELL",
    "qty": 0.5,
    "price": 95.0,
    "fees": 0.0
  }
]
```

## CLI Usage

Run the default price command with configured defaults:

```bash
python3 -m bs_pricer
```

Run an explicit price calculation:

```bash
python3 -m bs_pricer price --S 100 --K 100 --sigma 0.2 --T 1.0 --r 0.05 --no-persist
```

Persist a pricing run to SQLite:

```bash
python3 -m bs_pricer price --persist --db bs_pricer.sqlite3
```

List recent persisted runs:

```bash
python3 -m bs_pricer history --db bs_pricer.sqlite3 --limit 10
```

Show a persisted run:

```bash
python3 -m bs_pricer show --db bs_pricer.sqlite3 --run-id <run_id>
```

Show help:

```bash
python3 -m bs_pricer --help
python3 -m bs_pricer price --help
```

## Project Structure

```text
bs_pricer/
├─ bs_pricer/
│  └─ __init__.py
├─ src/
│  └─ bs_pricer/
│     ├─ __init__.py
│     ├─ __main__.py
│     ├─ _bs_core.py
│     ├─ app_streamlit.py
│     ├─ config.py
│     ├─ curves.py
│     ├─ greeks.py
│     ├─ implied_vol.py
│     ├─ pricing.py
│     ├─ scenario.py
│     ├─ surface.py
│     ├─ surface_grid.py
│     ├─ validation.py
│     ├─ db/
│     ├─ portfolio/
│     └─ service/
├─ openspec/
├─ tests/
│  ├─ cli/
│  ├─ db/
│  ├─ portfolio/
│  ├─ service/
│  └─ ui/
├─ streamlit_app.py
├─ pyproject.toml
├─ requirements.txt
└─ README.md
```

### Key Files

- `src/bs_pricer/_bs_core.py`
  Scalar Black-Scholes math helpers for normal CDF/PDF and d1/d2.
- `src/bs_pricer/pricing.py`
  Black-Scholes scalar pricing logic.
- `src/bs_pricer/greeks.py`
  Black-Scholes analytic Greeks and Greek dataclasses.
- `src/bs_pricer/implied_vol.py`
  Single-option implied volatility solver and solver diagnostics.
- `src/bs_pricer/curves.py`
  Payoff, intrinsic, time value, and checked theoretical value curve construction.
- `src/bs_pricer/scenario.py`
  Scenario presets, input shifting, selected-option repricing, first-order bridge, and residual logic.
- `src/bs_pricer/validation.py`
  Input validation, safe pricing entrypoint, and checked Greeks entrypoint.
- `src/bs_pricer/surface.py`
  Value-surface generation across spot/volatility grids.
- `src/bs_pricer/app_streamlit.py`
  Streamlit tabs and UI rendering.
- `src/bs_pricer/__main__.py`
  CLI parser and command dispatch for price/history/show.
- `src/bs_pricer/portfolio/`
  FIFO inventory and PnL logic.
- `src/bs_pricer/db/`
  SQLite persistence models and repository code.
- `src/bs_pricer/service/`
  Higher-level service orchestration for pricing and replay flows.
- `streamlit_app.py`
  Root Streamlit entrypoint used for deployment.

## Installation

Clone the repository and install dependencies:

```bash
git clone https://github.com/anderson930420/bs_pricer.git
cd bs_pricer
pip install -r requirements.txt
```

## Testing

Run the full test suite from the repository root:

```bash
python3 -m pytest
```

The test suite covers:

- scalar core helpers
- pricing behavior
- validation policy
- implied volatility solving
- Greeks conventions and checked API behavior
- scenario transformations and bridge decomposition
- value surface generation
- FIFO portfolio logic
- SQLite repository behavior
- pricing service flows
- CLI smoke tests
- Streamlit app import smoke test

## Roadmap

Potential next steps for the project:

- richer historical run exploration on top of the SQLite layer
- custom user-defined scenario presets
- more targeted UI and visualization tests
- packaging and release polish
