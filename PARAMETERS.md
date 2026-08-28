# Parameter Reference

All configurable parameters organized by group with defaults, ranges, and descriptions.

---

## General

| Parameter | Default | Range | Description |
|:---|:---|:---|:---|
| HTF Context Timeframe | 15 | Any TF | Higher timeframe for market context & bias |
| ATR Length | 14 | 5–50 | Period for ATR calculation |
| Show Timeframe Warning | true | — | Warn if chart is not 5M |

## Session Times

| Parameter | Default | Range | Description |
|:---|:---|:---|:---|
| NY Session Start | 0930 | HHMM | New York session start (ET) |
| NY Session End | 1600 | HHMM | New York session end (ET) |
| London Start | 0300 | HHMM | London session start (ET) |
| London End | 1200 | HHMM | London session end (ET) |
| Asia Start | 2000 | HHMM | Asia session start (ET) |
| Asia End | 0400 | HHMM | Asia session end (ET) |
| Timezone | America/New_York | TZ string | TradingView timezone (DST auto-handled) |
| Trade NY Session | true | — | Enable NY session trading |
| Trade London Session | false | — | Enable London session trading |
| Trade Asia Session | false | — | Enable Asia session trading |
| Close at Session End | true | — | Auto-close positions when session ends |

## 15M Context

| Parameter | Default | Range | Description |
|:---|:---|:---|:---|
| HTF Swing Length | 5 | 2–20 | Pivot lookback for 15M swing detection |
| Bias Lookback | 4 | 2–10 | Number of recent swings for bias calculation |
| Require HTF Bias | true | — | Entry must align with 15M bias direction |

## Liquidity Detection

| Parameter | Default | Range | Description |
|:---|:---|:---|:---|
| Liquidity Swing Length | 5 | 2–20 | Swing detection for liquidity pools |
| Equal H/L Tolerance | 0.15 | 0.01–1.0 | ATR multiple for equal level detection |
| Max Tracked Levels | 20 | 5–40 | Maximum liquidity levels tracked |
| Track PDH/PDL | true | — | Track previous day high/low |
| Track Session H/L | true | — | Track session highs/lows |
| Track Swing H/L | true | — | Track swing-based liquidity |
| Track Equal H/L | true | — | Track equal highs/lows |

## Liquidity Sweep

| Parameter | Default | Range | Description |
|:---|:---|:---|:---|
| Min Sweep Distance | 0.1 | 0.01–2.0 | Minimum sweep in ATR multiples |
| Max Sweep Distance | 3.0 | 0.5–10.0 | Maximum sweep in ATR multiples |
| Require Price Reclaim | true | — | Price must close beyond liquidity level |
| Min Wick Ratio | 0.3 | 0.1–0.9 | Minimum wick-to-range ratio on sweep candle |

## Market Structure Shift

| Parameter | Default | Range | Description |
|:---|:---|:---|:---|
| MSS Swing Length | 3 | 1–10 | Swing detection on 5M for MSS |
| Min Break Distance | 0.2 | 0.01–2.0 | Minimum break in ATR multiples |
| Close Confirmation | true | — | Require candle close beyond swing level |
| MSS Timeout | 15 | 3–60 | Max bars after sweep to wait for MSS |

## Displacement

| Parameter | Default | Range | Description |
|:---|:---|:---|:---|
| Require Displacement | true | — | MSS candle must show displacement |
| Body Size (×ATR) | 0.8 | 0.1–3.0 | MSS candle body minimum in ATR |
| Min Body/Range Ratio | 0.55 | 0.3–0.95 | Body must be this fraction of range |

## Volume Profile

| Parameter | Default | Range | Description |
|:---|:---|:---|:---|
| Enable VP | true | — | Enable volume profile calculation |
| VP Bucket Count | 30 | 10–60 | Number of price bins |
| Value Area (%) | 70.0 | 50–90 | Percentage of volume for value area |
| Range Buffer (%) | 0.5 | 0.1–2.0 | Extra range for VP boundaries |
| HVN Threshold | 1.5 | 1.1–3.0 | Multiple of average for HVN |
| LVN Threshold | 0.5 | 0.1–0.9 | Multiple of average for LVN |
| POC Proximity | 0.3 | 0.05–1.0 | ATR distance for "Near POC" |

## Retest

| Parameter | Default | Range | Description |
|:---|:---|:---|:---|
| Retest Timeout | 30 | 5–100 | Max bars to wait for retest |
| Retest at POC | true | — | Allow retest at POC level |
| Retest at VAL | true | — | Allow retest at VAL level |
| Retest at VAH | true | — | Allow retest at VAH level |
| Retest at MSS Level | true | — | Allow retest at broken structure |
| Retest at HVN | true | — | Allow retest at HVN level |
| Zone Width (×ATR) | 0.3 | 0.05–1.0 | Width of retest acceptance zone |
| Require Rejection | true | — | Require rejection candle at zone |

## Entry & Scoring

| Parameter | Default | Range | Description |
|:---|:---|:---|:---|
| Strict Mode | false | — | All mandatory conditions required |
| Min Score | 5 | 1–10 | Minimum score for entry |
| Weight: HTF Bias | 1 | 0–3 | Score for bias alignment |
| Weight: Sweep | 1 | 0–3 | Score for valid sweep |
| Weight: MSS | 1 | 0–3 | Score for valid MSS |
| Weight: Displacement | 1 | 0–3 | Score for displacement |
| Weight: VP Confluence | 1 | 0–3 | Score for VP alignment |
| Weight: Retest | 1 | 0–3 | Score for valid retest |
| Weight: Rejection | 1 | 0–3 | Score for rejection candle |
| Weight: Session | 1 | 0–3 | Score for active session |
| Setup Expiry | 40 | 5–120 | Bars until incomplete setup expires |

## Stop Loss

| Parameter | Default | Range | Description |
|:---|:---|:---|:---|
| SL Model | Hybrid | Enum | Structural, ATR, Sweep, or Hybrid |
| SL Buffer (×ATR) | 0.3 | 0–2.0 | Additional buffer beyond structural SL |
| ATR SL Multiplier | 1.5 | 0.5–5.0 | Multiplier for ATR-based SL |
| Max SL Distance | 4.0 | 1.0–10.0 | Maximum SL in ATR multiples |

## Take Profit

| Parameter | Default | Range | Description |
|:---|:---|:---|:---|
| TP Model | Fixed R:R | Enum | Fixed, Liquidity, Session, VAH/VAL, Hybrid |
| TP1 R:R | 1.5 | 0.5–5.0 | First target risk:reward |
| TP2 R:R | 2.5 | 1.0–8.0 | Second target risk:reward |
| TP3 R:R | 4.0 | 1.5–15.0 | Third target risk:reward |
| TP1 Exit (%) | 40 | 10–100 | Position % closed at TP1 |
| TP2 Exit (%) | 30 | 0–90 | Position % closed at TP2 |
| Min R:R Filter | 1.2 | 0.5–5.0 | Reject trades below this R:R |

## Risk Management

| Parameter | Default | Range | Description |
|:---|:---|:---|:---|
| Risk Per Trade (%) | 1.0 | 0.1–5.0 | Equity/capital risked per trade |
| Size from Equity | true | — | Use current equity vs initial capital |
| Max Daily Loss (%) | 3.0 | 0.5–10.0 | Daily loss limit |
| Max Daily Trades | 3 | 1–10 | Maximum trades per day |
| Max Consecutive Losses | 3 | 1–10 | Stop trading after N consecutive losses |
| Max Positions | 1 | 1–3 | Maximum simultaneous positions |

## Trade Management

| Parameter | Default | Range | Description |
|:---|:---|:---|:---|
| Enable Break-Even | true | — | Move SL to entry after profit target |
| BE Trigger (×R) | 1.0 | 0.3–3.0 | R-multiple to trigger break-even |
| Enable Trailing | true | — | Enable trailing stop |
| Trail Start (×R) | 1.5 | 0.5–5.0 | R-multiple to start trailing |
| Trail Distance (×ATR) | 1.0 | 0.3–3.0 | Trailing stop distance |
| Max Holding Time | 60 | 10–200 | Maximum bars to hold a position |
| Cooldown (bars) | 6 | 0–30 | Pause between trades |

## 1M Refinement

| Parameter | Default | Range | Description |
|:---|:---|:---|:---|
| Enable 1M Refinement | false | — | Use 1M micro-structure for entry timing |
| 1M Swing Length | 3 | 1–10 | Swing detection on 1M data |

## Parameter Categories

### Core Parameters (affect strategy logic)
- HTF Swing Length, MSS Swing Length, Min Break Distance
- Displacement Body/Range ratios
- Risk Per Trade, SL/TP models

### Optional Filters (can be disabled)
- Require HTF Bias, Require Displacement, Require Rejection
- VP enable, 1M Refinement enable
- Equal H/L tracking

### Experimental (use with caution)
- Scoring weights (require backtest validation)
- VP bucket count (performance impact)
- Strict mode vs scoring mode
