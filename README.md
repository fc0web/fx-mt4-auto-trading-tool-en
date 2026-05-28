# FX / MT4 Fully Automated Trading Tool (English Edition)

> **An open-source MQL4 Expert Advisor (EA) for MetaTrader 4.**
> **Free, MIT-licensed, no IB / no affiliate links, no performance claims.**

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

> Japanese (full v4) edition: https://github.com/fc0web/fx-mt4-auto-trading-tool

---

## ⚠ Please read first — important risk notice

This repository distributes the **source code** of an MT4 Expert Advisor (EA). Please understand the following before using.

### What this tool does **NOT** do

- **It does not provide investment advice.** No statements like "you should buy this pair" or "this timeframe is profitable" are included.
- **It is not a managed-trading service.** The EA runs on **your own MT4** against **your own broker account**. The repository publishers have no involvement in your trades.
- **No performance is guaranteed.** No win rates, expected values, or past-result figures are presented. Any such figures, if presented, would not guarantee future results.
- **No IB (Introducing Broker) or affiliate links, no specific broker steering.**

### Material risks inherent in this EA

★★★ The following is an honest description of the EA's design. We do not hide it ★★★

1. **FX trading itself carries the risk of losses exceeding deposited funds.** Statistics show that many retail FX traders lose money.
2. **This EA includes Nanpin (averaging-down) and Martingale-multiplier functionality.** Defaults:
   - Nanpin: **ON**
   - Martingale multiplier: **2.0x** (lot size doubles each averaging-down step)
   - Maximum nanpin steps: **100**
3. **The mathematical nature of Martingale strategies**:
   - 10 nanpin layers at 2x = **2^10 = 1,024×** the base lot
   - 17 layers ≈ **131,072×**, 20 layers ≈ **1,048,576×**
   - The strategy bets on eventual reversal; **if reversal does not come**, the result is **total loss of the account balance**.
   - This is **not a defect of this software**; it is a **mathematical property of Martingale strategies**.
4. **Running this EA with default settings on a live account carries account-loss risk** under strong adverse trends. Please verify all parameter behavior on a demo account first and understand what each parameter does.

### Strong recommendations

1. **Start on a demo account.** Do not use a live account until you understand the behavior of all parameters.
2. **Start with the minimum lot size.** 0.01 lot (micro lot) is the recommended starting point.
3. **Run backtests in the MT4 Strategy Tester.** Note that backtest results do not guarantee future performance.
4. **Disable parameters you do not understand.** Most features are OFF by default.
5. **The publishers and copyright holders accept no responsibility for any loss or damage arising from the use of this software.** See LICENSE.

---

## ★ Honest scope of this English edition

This English edition contains the **base version (v2-equivalent)** of the EA. It is **smaller** than the Japanese v4 edition and does **not** include the following features that exist in the Japanese repository ( https://github.com/fc0web/fx-mt4-auto-trading-tool ):

- v3.0 Grid order functionality
- v4.0 feature group (A)–(H):
  - (A) Multi-indicator entry (3 indicators × AND/OR/Majority via iCustom)
  - (B) MM (money management, balance-proportional / risk-percent)
  - (C) Entry minute-of-hour restriction
  - (D) Time-node forced exit (close at 30/60-minute boundaries)
  - (E) Bar-count exit (close after N bars from initial entry)
  - (F) Extended trading time windows (3 zones + stop window)
  - (G) Signal-based exit (separate exit indicator)
  - (H) MA-distance entry / exit (mean-reversion / trend-following / trend filter)

If you need those features, please use the Japanese edition or wait for an English port of v4.

---

## Repository contents

| File | Description |
|---|---|
| `Object_EA_EN.mq4` | EA that detects entry signals from **chart objects** (arrow code / object color) |
| `Buffer_EA_EN.mq4` | EA that detects signals from **iCustom buffer reads** of an indicator |
| `README.md` | This file |
| `LICENSE` | MIT license |
| `.gitignore` | Excludes compiled `.ex4` and similar |

★ **The Object edition and the Buffer edition share the same core trading logic** (averaging-down / pyramiding / trailing / RCI / etc.); they differ only in how they read entry signals from your indicator. Choose based on your indicator:

- Indicator that **draws arrows or dots on the chart as chart objects** → **Object edition**
- Standard indicator that **writes numbers to a buffer** (moving averages, RSI, MACD, Stochastic, etc.) → **Buffer edition**

---

## Installation

1. Download `Object_EA_EN.mq4` or `Buffer_EA_EN.mq4`.
2. In MT4, open the data folder: `File` → `Open Data Folder`.
3. Copy the file into `MQL4/Experts/`.
4. Launch MetaEditor → compile (F7) → confirm that a corresponding `.ex4` is generated without errors.
5. In MT4's Navigator, drag the EA from "Expert Advisors" onto a chart.
6. **Review the parameters** in the dialog before clicking OK. Running the defaults on a live account is **not** recommended.

★ Confirm that MT4's `AutoTrading` button is enabled. A smiley `:)` on the EA in the chart's top-right means it is running.

★ **Always test on a demo account before going live.**

---

## Parameter reference

Both EAs share the parameter layout below. Section by section.

### Main settings (`_MAIN_SETTING`)

| Parameter | Default | Description |
|---|---|---|
| `Lots` | 0.1 | Base lot size per trade. |
| `maxPosition` | 10 | Maximum concurrent positions (safety cap). |
| `TakeProfit` | 0 | Take-profit in Points (0 = OFF). |
| `StopLoss` | 0 | Stop-loss in Points (0 = OFF). |
| `useSlippage` | true | Whether to enforce a slippage cap. |
| `Slippage` | 3 | Max allowed slippage (Point). |
| `MagicNumber` | 4040404 (Object) / 400000 (Buffer) | Magic number identifying this EA's orders. Use a unique number per EA. |
| `useDoten` | false | Reverse function: on opposite signal, close current and open opposite. |

### Money-based close settings (`_eXiT`)

| Parameter | Default | Description |
|---|---|---|
| `takeP_EN` | 0 | Take-profit target as an account-currency amount (0 = OFF). |
| `stopL_EN` | 0 | Stop-loss target as an account-currency amount. **Enter as a negative number**, e.g. −10000. 0 = OFF. |

### Averaging-down / Nanpin settings (`_nAnpIn`) — ★ highest-risk section ★

| Parameter | Default | Description |
|---|---|---|
| `useNan` | **true** | **Averaging-down ON/OFF** (★ ON by default — be cautious). |
| `maxNan_Buy` | 100 | Max averaging-down steps on Buy side. |
| `maxNan_Sel` | 100 | Max averaging-down steps on Sell side. |
| `nanDistBuy` | 200 | Buy-side averaging interval (Point). |
| `nanDistSel` | 200 | Sell-side averaging interval (Point). |
| `nanMartinBuy` | **2.0** | **Buy-side Martingale multiplier** (★ lot × 2.0 each step). |
| `nanMartinSel` | **2.0** | **Sell-side Martingale multiplier**. |
| `useRescue` | false | Rescue function ON/OFF. |
| `rescueStart` | 4 | Rescue trigger step (from which averaging step rescue kicks in). |
| `takeP_Rescue` | 10 | Rescue width (Point) — closes all positions early at (rescue-step average ± width). |
| `nanIntStart` (Object only) | 0 | Step from which an inter-averaging delay applies (0 = OFF). |
| `nanIntMinute` (Object only) | 30 | Inter-averaging delay (minutes). |

★ Setting the Martingale multipliers to **1.0** keeps lot size constant across averaging steps. Risk is lower but so is the "averaged price" effect.

### Pyramiding settings (`_pIlA`)

Adding to a winning position (the opposite of nanpin). Default multiplier is also 2.0x.

| Parameter | Default | Description |
|---|---|---|
| `usePil` | true | Pyramiding ON/OFF. |
| `maxPil_Buy/Sel` | 100 | Max layers. |
| `pilDistBuy/Sel` | 200 | Layer interval (Point). |
| `pilMartinBuy/Sel` | 2.0 | Multiplier. |

### Trailing stop settings (`_tRaIl`)

| Parameter | Default | Description |
|---|---|---|
| `use_trail` | false | Trailing stop ON/OFF. |
| `trailLogic` | 0 | 0 = Trailing stop / 1 = Break-even. |
| `trailingStop` | 200 | Trigger Point (activates once unrealized profit exceeds this). |
| `trail_haba` | 150 | Trail step (Point). |

### RCI filter settings (`RSISETTi`)

| Parameter | Default | Description |
|---|---|---|
| `useRCI` | false | RCI filter ON/OFF. |
| `rci_period` | 9 | RCI period. |
| `rci_limitBuy` | 60.0 | Buy threshold (Buy allowed only when RCI ≤ this value). |
| `rci_limitSel` | −60.0 | Sell threshold (Sell allowed only when RCI ≥ this value). |

### Real-time evaluation

| Parameter | Default | Description |
|---|---|---|
| `useRealtime` | false | If true, evaluates on the current (forming) candle without waiting for close. Be cautious with repainting indicators. |

### Signal settings (`_SIGNAL_SETTING`)

**Object edition**: chart-object color / ArrowCode method.
- `CustomIndicatorName`: name of the indicator drawing the signal arrows/dots.
- `BuyEntryArrowCode` / `BuyEntryColor`: Buy entry detection (arrow code or color).
- `SellEntryArrowCode` / `SellEntryColor`: Sell entry detection.
- `Buy/SellExitArrowCode` / `Buy/SellExitColor`: exit detection per side.
- `*SignalShift`: bar shift at which each signal is read.

**Buffer edition**: `iCustom` buffer method.
- `CustomIndicatorName`: name of the indicator.
- `BuyEntrySignalIndex` / `SellEntrySignalIndex`: buffer index.
- `BuyExitSignalIndex` / `SellExitSignalIndex`: exit buffer index.
- `*SignalShift`: bar shift.

### Entry time setting (`_TIME_SETTING`)

| Parameter | Default | Description |
|---|---|---|
| `UseTradeTime` | false | Time restriction ON/OFF. |
| `Trade_StartHour/Minute` | 0 | Window start. |
| `Trade_EndHour/Minute` | 0 | Window end. |

---

## FAQ

### Q1. Object edition or Buffer edition — which should I use?

A. It depends on how your indicator emits signals:
- **Indicators that draw arrows/dots as chart objects** (ZigZag-arrow family, arrow-marker indicators) → **Object edition**
- **Standard indicators that write to buffers** (MA, RSI, MACD, Stochastic, etc.) → **Buffer edition**

### Q2. Can I run the defaults safely?

A. **Not recommended.** Defaults are Nanpin ON + 2.0x Martingale + 100 max steps. Under strong adverse trends this carries substantial loss risk. Please consider the following before going live:
- Reduce max nanpin steps (e.g. `maxNan_Buy/Sel = 5`).
- Reduce the Martingale multiplier (e.g. `nanMartinBuy/Sel = 1.0` for constant lot — lower risk).
- Start with the minimum lot (0.01).
- Always test on a demo first.

### Q3. Which currency pair / timeframe is recommended?

A. **This repository deliberately recommends none.** Recommending a specific pair / timeframe leans toward investment advice, so we honestly recommend nothing. Please decide through your own testing.

### Q4. Where are the backtest results / win rates?

A. **Not published here.** Backtest results do not guarantee future results, and presenting "win rate" figures leans toward investment-advisory territory under Japanese law. Please run the MT4 Strategy Tester yourself.

### Q5. I lost money. Will I be compensated?

A. **No.** This software is distributed under MIT "AS IS" with no warranty of merchantability or fitness for any purpose. Please see LICENSE.

### Q6. Can I use this commercially?

A. Yes — MIT permits commercial use. However, if you redistribute it with **assertive performance claims** ("guaranteed wins", "X% win rate"), you (the redistributor) are personally responsible for the resulting consumer-protection and securities-regulation exposure in your jurisdiction. The original author and this repository's publishers take no such responsibility.

---

## License

[MIT License](LICENSE) — free to modify and redistribute. The following is strongly **encouraged**, not legally required:

- Respect the **honest culture** of this repository: do not inflate performance, do not hide the Martingale risk, do not add IB links.
- Do not fork into hype-style "guaranteed X% wins" marketing — this would violate the design intent.

This is a customary norm, not a legal obligation under MIT.

---

## Author

- **Nobuki Fujimoto** — independent researcher (FX background).
- Related projects:
  - [fx-mt4-auto-trading-tool](https://github.com/fc0web/fx-mt4-auto-trading-tool) — Japanese v4 edition with grid + (A)–(H) features.
  - [honest-confluence-mt4](https://github.com/fc0web/honest-confluence-mt4) — same author's "hype antidote" indicator (effective independent count N_eff).
  - [Rei-AIOS Paper 158 (Collatz Exit Layer)](https://doi.org/10.5281/zenodo.20435288) — separate honest negative-progress academic paper.
- This tool is the open-source release of an automated trading EA developed personally by the author.

## Disclaimer

- This software is provided **"AS IS"**, without warranty of any kind, express or implied.
- The author and contributors shall not be liable for any losses or damages (including trading losses, opportunity costs, data losses, etc.) arising from the use or inability to use this software.
- This software does **not** constitute investment advice or any other regulated financial service.
- Past trading results (including backtest results) do **not** guarantee future profits.
- FX trading is leveraged. Losses may exceed deposited funds.
- Japanese FSA has repeatedly warned about the use of unlicensed offshore FX brokers. Choose your broker carefully.
- Use of this software is entirely at your own risk.
