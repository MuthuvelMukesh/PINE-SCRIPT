# XAUUSD Liquidity Sweep + MSS + VP Intraday Trading System

## Overview

A fully rule-based, backtestable TradingView strategy for XAUUSD intraday trading during the New York session. Built in Pine Script v6.

**Core Logic Flow:**
```
15M Context (WHERE) → 5M Execution (WHEN) → VP (VALUE) → MSS (CONFIRM) → 1M (OPTIONAL PRECISION)
```

## Architecture

Single-file Pine Script v6 strategy with 24 internal sections:

| Section | Purpose |
|:---|:---|
| 1-2 | Enums, Type Definitions (UDTs) |
| 3 | Input Configuration Panel (17 groups) |
| 4 | MTF Data Requests (15M, 1M, Daily) |
| 5 | Utility Functions |
| 6 | Session Management (NY, London, Asia) |
| 7 | 15M Market Context & Bias Engine |
| 8 | Liquidity Detection (PDH/PDL, Swing, Equal H/L) |
| 9 | Liquidity Sweep Engine |
| 10 | 5M Market Structure Shift (MSS) |
| 11 | Displacement Engine |
| 12 | Volume Profile (POC/VAH/VAL/HVN/LVN) |
| 13 | Retest Engine |
| 14 | Entry Scoring System |
| 15 | 1M Optional Refinement |
| 16 | No-Trade Filters |
| 17 | State Machine |
| 18 | Position Sizing & Risk |
| 19 | Order Execution |
| 20 | Trade Management (BE, Trail, Partials) |
| 21 | Statistics Tracking |
| 22 | Visualization |
| 23 | Alert System (JSON structured) |
| 24 | Background Coloring & Plots |

## State Machine

```
IDLE → SWEEP_CONFIRMED → WAITING_MSS → MSS_CONFIRMED → DISP_CONFIRMED
→ VP_ACTIVE → WAIT_RETEST → RETEST_ACTIVE → ENTRY_CONFIRMED → IN_TRADE
→ COOLDOWN → IDLE
```

## Installation

1. Open TradingView and navigate to **Pine Editor**
2. Create a new script
3. Copy the entire contents of `XAUUSD_LiqSweep_MSS_VP.pine` into the editor
4. Click **Save** and give it a name
5. Click **Add to Chart**
6. **Important:** Set your chart to the **5-minute** timeframe on **XAUUSD**
7. Configure inputs via the strategy Settings panel

## Quick Start

1. Add the strategy to a 5M XAUUSD chart
2. Default settings are tuned for NY session trading
3. The dashboard (top-right) shows current state, bias, and statistics
4. Session backgrounds: Blue = NY, Purple = London, Orange = Asia
5. Watch the state label to track setup progression
6. Review the Strategy Tester tab for backtest results

## Anti-Repainting Measures

- All `request.security()` calls use `close[1]` + `lookahead_on` pattern (confirmed bars only)
- `calc_on_every_tick = false` (strategy evaluates at bar close)
- `process_orders_on_close = false` (orders fill at next bar open)
- No future-bar references or `lookahead_on` without `[1]` offset
- 1M data via `request.security_lower_tf()` uses only intrabar data from current bar

## Known Limitations

1. **Volume Profile** uses bucket-based approximation (distributes volume across price range). Not equivalent to TradingView's native VP indicator
2. **1M Refinement** has limited granularity (~5 data points per 5M bar)
3. **Drawing limits**: Max 500 of each type (lines, labels, boxes). Old objects auto-managed
4. **Computation time**: With all features enabled on long backtests, may approach TradingView's ~40s limit. Disable VP visualization for large-scale backtests
5. **Spread/Slippage**: Backtesting uses simplified models. Real execution may differ
6. **`request.footprint()`** is not used (requires Premium plan). Custom VP calculation used instead

## Strategy Parameters

See the **Settings** panel in TradingView, organized into 17 groups:
- General, Session Times, 15M Context, Liquidity Detection, Liquidity Sweep
- Market Structure Shift, Displacement, Volume Profile, Retest
- Entry & Scoring, Stop Loss, Take Profit, Risk Management
- Trade Management, 1M Refinement, Visualization, Alerts

## Disclaimer

This strategy is a framework for backtesting and research. It does **NOT** guarantee profitability. Past performance does not indicate future results. Always validate with out-of-sample testing before risking real capital.
