# Black-Scholes Pricer

[English](README.md) | 繁體中文

Black-Scholes Pricer 是一個以 Python 與 Streamlit 建立的互動式金融工程風險分析工具。

這個專案實作了 European call / put pricing、implied volatility solving、analytic Greeks、scenario analysis、first-order Greek bridge decomposition、payoff / value curves、option value surfaces，以及 FIFO trade-based PnL workflow，並以可測試的 `src/` package layout 組織程式碼。

這個專案的目的不是建立交易系統，而是展示如何把一個金融工程模型實作成可重用、可驗證、可互動展示的 risk analysis tool。

---

## 作品集定位

| 面向               | Black-Scholes Pricer 展示的能力                                                |
| ---------------- | ------------------------------------------------------------------------- |
| 金融工程             | Black-Scholes pricing、implied volatility、Greeks、payoff / value analysis   |
| 風險分析             | Scenario repricing、Greek bridge decomposition、value surfaces、PnL heatmaps |
| 軟體工程             | `src/` package layout、CLI entrypoint、validation layer、tests               |
| 產品思維             | 使用 Streamlit 建立可互動的 single-option risk analysis interface                 |
| 資料 / persistence | SQLite-backed run history 與 FIFO trade-based PnL workflow                 |
| 成果展示             | 可直接開啟的 live demo app，適合作品集與面試展示                                           |

---

## 這個專案解決什麼問題？

許多 option-pricing side project 只停留在單一 Black-Scholes formula，例如輸入 `S`、`K`、`T`、`r`、`sigma` 後輸出一個 option price。

Black-Scholes Pricer 將這個公式延伸成一個完整的 risk analysis workflow：

1. 在 pricing 前先驗證 option inputs。
2. 計算 European calls 與 puts 的理論價格。
3. 根據市場 option price 反解 implied volatility。
4. 計算 analytic Greeks，並明確定義市場慣例。
5. 執行 selected-option scenario analysis。
6. 將 scenario repricing 拆解成 first-order Greek effects 與 residual。
7. 視覺化 payoff、current theoretical value、spot / volatility surfaces。
8. 檢查 long / short PnL 與 FIFO trade-based realized / unrealized PnL。

這個專案展示的是：

> 如何把一個量化金融公式，做成可維護、可測試、可互動使用的金融工程工具。

---

## Live Demo

[Open the Streamlit app](https://anderson930420-bs-pricer.streamlit.app/)

Live demo 支援：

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

## 系統流程

```text
Option Inputs
  → Input Validation
  → Black-Scholes Pricing Core
  → Greeks / Implied Volatility / Scenario Engine
  → Curves / Surfaces / PnL Workflows
  → Streamlit App + CLI
  → Optional SQLite Persistence
```

這個專案刻意將 scalar model math 與 application workflows 分離。
Pricing、Greeks、implied volatility、scenarios、surfaces、portfolio PnL、CLI behavior 與 UI rendering 被拆成不同模組，因此模型邏輯可以獨立於介面被測試。

---

## 架構圖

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

## 目前能力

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
* scenario presets for spot、volatility、time、rate shifts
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

## Installation / Development Setup

Clone repository 並安裝 dependencies：

```bash
git clone https://github.com/anderson930420/bs_pricer.git
cd bs_pricer
pip install -r requirements.txt
```

---

## App Usage

從 repository root 啟動 Streamlit app：

```bash
streamlit run streamlit_app.py
```

App sidebar 可控制：

* spot price
* strike price
* time to maturity
* volatility
* risk-free rate
* selected option type for scenario analysis
* surface grid settings
* heatmap mode settings

---

## CLI Usage

執行預設 pricing command：

```bash
python3 -m bs_pricer
```

執行指定參數的 price calculation：

```bash
python3 -m bs_pricer price --S 100 --K 100 --sigma 0.2 --T 1.0 --r 0.05 --no-persist
```

將 pricing run 存入 SQLite：

```bash
python3 -m bs_pricer price --persist --db bs_pricer.sqlite3
```

列出近期 persisted runs：

```bash
python3 -m bs_pricer history --db bs_pricer.sqlite3 --limit 10
```

查看特定 persisted run：

```bash
python3 -m bs_pricer show --db bs_pricer.sqlite3 --run-id <run_id>
```

---

## 主要功能說明

### Price & Greeks

Price & Greeks tab 會顯示目前 call / put prices，以及對應的 call / put Greek values。

Greeks 使用以下定義：

* delta = `dV/dS`
* gamma = `d2V/dS2`
* vega = `dV/dsigma`，其中 volatility 以 decimal 表示，例如 `0.20`
* theta = market-convention theta，也就是 `-dV/dT`
* rho = `dV/dr`，其中 rate 以 decimal 表示，例如 `0.05`

UI 也會顯示 daily theta、vega per volatility point、rho per rate point。
如果 time to expiry 為 0 或 volatility 為 0，price 仍可計算，但 analytic Greeks 會顯示為 unavailable。

### Implied Volatility

Implied Volatility tab 使用目前的 spot、strike、time to maturity、risk-free rate inputs。
使用者可以選擇 call 或 put，輸入 market option price，app 會解出能讓 Black-Scholes model price 符合市場價格的 volatility。

該 tab 會顯示：

* implied volatility percentage
* solved volatility 下的 model price
* price error
* solver iterations
* valid price range

solver 會檢查 no-arbitrage price bounds，並拒絕 expiry case，因為到期時 option value 不再能唯一對應 implied volatility。

### Scenario Analysis

Scenario Analysis tab 會針對 selected option type，例如 `Long Call` 或 `Long Put`，執行情境分析。

每個 preset scenario 會顯示：

* base price
* changed inputs with before / after values
* scenario price
* actual repricing change
* first-order approximate change
* bridge table

Greek bridge 會使用 base-case Greeks，將 repricing 拆成 delta、vega、theta、rho、first-order approximation、actual repricing change 與 residual。
Residual 代表 first-order Greeks 無法解釋的部分，例如 gamma 或其他非線性效果。

### Payoff & Value Curves

Payoff & Value Curves tab 讓使用者在一段 spot-price range 內檢查 selected call 或 put。

圖表會顯示：

* payoff at expiration
* current theoretical Black-Scholes value
* intrinsic value
* time value

Time value 會顯示為 theoretical value 與 intrinsic value 的差異。

### Surfaces and PnL Heatmaps

Surfaces tab 會在 spot price 與 volatility grid 上產生 call / put heatmaps。

Price mode 顯示 option value。
PnL mode 則使用同一個 value surface 計算：

```text
PnL = (current option value - entry price) * quantity
```

並依照 position direction 調整：

* `Long` = positive exposure to price changes
* `Short` = sign-inverted PnL

### FIFO PnL Workflow

FIFO PnL workflow 可以用 JSON trades 檢查：

* realized PnL
* unrealized PnL
* total net PnL
* remaining FIFO lots

Example JSON input：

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

---

## 工程品質證據

建議驗證指令：

```bash
python3 -m pytest
```

Test suite covers:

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

## 專案邊界

這個專案不聲稱自己是：

* live trading system
* options trading bot
* broker integration layer
* full volatility surface calibration engine
* multi-asset portfolio risk platform
* professional derivatives risk system 的替代品

目前模型是 no-dividend European Black-Scholes implementation。
因此它最適合被理解為金融工程與軟體設計作品集專案，而不是 production trading infrastructure。

---

## 與其他作品的關係

Black-Scholes Pricer 是我作品集中展示 financial engineering model implementation 的專案。

```text
bs_pricer
  → 展示 option pricing、Greeks、scenario analysis、risk-tool UI design

AlphaForge
  → 展示 ML-oriented quantitative research validation 與 artifact reporting

SignalForge
  → 展示標準化 signal-generation artifacts，供 AlphaForge 使用

agent-taskflow
  → 展示 human-gated automation、validation、proof-of-work workflow 設計能力
```

這四個作品共同呈現的方向是：

> 建立具備清楚模型邊界、可測試 workflow、可重現輸出與可審查成果的量化 / 金融工程工具鏈。
