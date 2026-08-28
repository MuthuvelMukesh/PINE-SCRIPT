# Strategy Rules Reference

## Complete Deterministic Rule Set

This document defines every rule algorithmically. No subjective interpretation is permitted.

---

## 1. 15M Bias Classification

**Algorithm:**
1. Collect last N confirmed 15M swing highs and swing lows (N = `HTF Bias Lookback`)
2. Count Higher Highs (HH) and Lower Highs (LH) from swing high sequence
3. Count Higher Lows (HL) and Lower Lows (LL) from swing low sequence
4. `bullScore = HH_count + HL_count`
5. `bearScore = LH_count + LL_count`

**Classification:**
- `BULLISH` if `bullScore > bearScore` AND `bullScore >= 2`
- `BEARISH` if `bearScore > bullScore` AND `bearScore >= 2`
- `NEUTRAL` otherwise

---

## 2. Liquidity Level Identification

**Sources (configurable):**

| Type | Definition | Side |
|:---|:---|:---|
| PDH | Previous daily high | Buy-side |
| PDL | Previous daily low | Sell-side |
| Session H | Previous session high (NY/London/Asia) | Buy-side |
| Session L | Previous session low | Sell-side |
| Swing H | 5M pivot high (left=right=`Swing Length`) | Buy-side |
| Swing L | 5M pivot low | Sell-side |
| Equal H | Two swing highs within `tolerance × ATR` | Buy-side |
| Equal L | Two swing lows within `tolerance × ATR` | Sell-side |

**Equal H/L Rule:** `|swingA - swingB| ≤ ATR × eqTolATR`

---

## 3. Liquidity Sweep

**Bullish Sweep (sell-side):**
1. `low < liquidityLevel.price` (price trades below sell-side liquidity)
2. If reclaim required: `close > liquidityLevel.price`
3. `sweepDistance = liquidityLevel.price - low`
4. `ATR_normalized = sweepDistance / ATR`
5. `minSweepATR ≤ ATR_normalized ≤ maxSweepATR`
6. `lowerWickRatio ≥ minWickRatio`

**Bearish Sweep (buy-side):**
1. `high > liquidityLevel.price` (price trades above buy-side liquidity)
2. If reclaim required: `close < liquidityLevel.price`
3. `sweepDistance = high - liquidityLevel.price`
4. Same ATR and wick validations as above

**Rejection criteria (prevents false sweeps):**
- Minimum sweep distance prevents noise
- Maximum sweep distance prevents trend moves from being classified as sweeps
- Wick ratio ensures the sweep has rejection character

---

## 4. Market Structure Shift (MSS)

**Bullish MSS (after sell-side sweep):**
1. Valid sell-side sweep confirmed
2. `close > lastSwingHigh5` (with close confirmation)
   OR `high > lastSwingHigh5` (without close confirmation)
3. `breakDistance = close - lastSwingHigh5`
4. `breakDistance / ATR ≥ mssMinBreak`
5. Must occur within `mssTimeout` bars of sweep

**Bearish MSS (after buy-side sweep):**
1. Valid buy-side sweep confirmed
2. `close < lastSwingLow5` (with close confirmation)
3. Same distance and timeout rules

---

## 5. Displacement

**Valid Displacement:**
1. MSS candle body is in the correct direction (bullish close > open, bearish close < open)
2. `bodySize / candleRange ≥ dispBodyRatio`
3. `bodySize / ATR ≥ dispBodyATR`

If displacement is required but fails → setup invalidated.

---

## 6. Volume Profile

**Calculation:**
1. Define range: `[min(sweepPrice, mssPrice) - buffer, max(sweepPrice, mssPrice) + buffer]`
2. Divide range into `vpBuckets` equal price bins
3. For each new bar, distribute volume into bins using 1M LTF data (or bar range fallback)
4. POC = bin with highest accumulated volume
5. Value Area = expand from POC until `vpVAPct%` of total volume is captured
6. VAH = upper boundary of value area
7. VAL = lower boundary of value area
8. HVN = bins with volume ≥ `hvnMult × average`
9. LVN = bins with volume ≤ `lvnMult × average`

---

## 7. Value Location Classification

| Classification | Condition |
|:---|:---|
| NEAR_POC | `|price - POC| ≤ ATR × pocProxATR` |
| AT_VAH | `|price - VAH| ≤ ATR × pocProxATR` |
| AT_VAL | `|price - VAL| ≤ ATR × pocProxATR` |
| ABOVE_VALUE | `price > VAH` |
| BELOW_VALUE | `price < VAL` |
| INSIDE_VALUE | `VAL < price < VAH` |

---

## 8. Retest

**Valid Retest Zones (priority order):**
1. POC ± zoneWidth
2. Nearest HVN ± zoneWidth
3. VAL (bullish) or VAH (bearish) ± zoneWidth
4. MSS broken level ± zoneWidth

`zoneWidth = ATR × retestZoneATR`

**Bullish Retest:** `low ≤ zoneHigh AND close > zoneLow`
**Bearish Retest:** `high ≥ zoneLow AND close < zoneHigh`

**Rejection Candle (if required):**
- Bullish: wicked into zone, closed above zone, `lowerWickRatio ≥ 0.4`
- Bearish: wicked into zone, closed below zone, `upperWickRatio ≥ 0.4`

---

## 9. Entry Scoring

| Condition | Weight |
|:---|:---|
| HTF bias agrees | `wBias` |
| Valid sweep | `wSweep` |
| Valid MSS | `wMSS` |
| Valid displacement | `wDisp` |
| VP confluence | `wVP` |
| Valid retest | `wRetest` |
| Rejection candle | `wReject` |
| In active session | `wSession` |

**Entry allowed:** `score ≥ minScore`
**Strict mode:** ALL mandatory conditions must pass AND score ≥ minScore

---

## 10. No-Trade Filters

Entry rejected if ANY of:
- `dailyPnL < -(equity × maxDailyLoss%)`
- `dailyTradeCount ≥ maxDailyTrades`
- `consecutiveLosses ≥ maxConsecLoss`
- `openPositions ≥ maxPositions`
- Not in active session
- Setup expired (exceeded `setupTimeout` bars)
- R:R below `minRR`

---

## 11. Stop Loss

| Model | Long SL | Short SL |
|:---|:---|:---|
| Structural | `min(sweepPrice, retestZoneLow) - buffer` | `max(sweepPrice, retestZoneHigh) + buffer` |
| ATR | `entry - ATR × slATRMult` | `entry + ATR × slATRMult` |
| Sweep | `sweepPrice - buffer` | `sweepPrice + buffer` |
| Hybrid | Structural first, ATR fallback | Same |

`buffer = ATR × slBuffer`
Max SL enforced: `|entry - SL| ≤ ATR × maxSLATR`

---

## 12. Take Profit

| Model | TP1 | TP2 | TP3 |
|:---|:---|:---|:---|
| Fixed R:R | `entry ± slDist × tp1RR` | `× tp2RR` | `× tp3RR` |
| Liquidity | 40% of distance to target | 66% | Nearest liquidity |
| Session H/L | Session extreme | Mid-point | Daily extreme |
| VAH/VAL | POC | VAH or VAL | Daily extreme |
| Hybrid | Fixed R:R, TP3 = max(R:R, liquidity) | Same | Same |

Partial exits: TP1 = `tp1Pct%`, TP2 = `tp2Pct%`, Runner = remainder

---

## 13. Trade Management

- **Break-Even:** When `unrealizedR ≥ beTriggerR`, move SL to entry price
- **Trailing Stop:** When `unrealizedR ≥ trailStartR`, trail SL at `high - ATR × trailATR` (long)
- **Max Hold:** Close after `maxHoldBars` bars
- **Session Close:** Close at session end if enabled
- **Cooldown:** `cooldownBars` pause after each trade

---

## 14. Position Sizing

```
riskCash = capitalBase × riskPct / 100
lossPerContract = |entry - SL| × syminfo.pointvalue
positionSize = riskCash / lossPerContract
```

`capitalBase` = `strategy.equity` (dynamic) or `strategy.initial_capital` (fixed)
