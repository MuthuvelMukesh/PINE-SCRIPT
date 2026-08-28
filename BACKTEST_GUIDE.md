# Backtesting Guide

## Setup

1. Add the strategy to a **5-minute XAUUSD** chart
2. Open the **Strategy Tester** tab (bottom panel in TradingView)
3. Set your desired date range in chart settings
4. Configure strategy inputs via the gear icon

## Recommended Backtest Approach

### Phase 1: Default Settings Validation
1. Run with all defaults on 3-6 months of data
2. Review total trades, win rate, profit factor
3. Check the on-chart dashboard for session breakdown
4. **Do NOT optimize yet**

### Phase 2: Core Logic Validation
Test each component in isolation:

| Test | How |
|:---|:---|
| Sweep detection only | Set Min Score = 1, disable all weights except Sweep |
| MSS quality | Check MSS markers visually — are they at real structure breaks? |
| VP accuracy | Compare POC/VAH/VAL lines against TradingView's built-in VP indicator |
| Retest zones | Are retest boxes appearing at meaningful confluences? |

### Phase 3: Parameter Sensitivity
Change ONE parameter at a time, record results:

| Parameter | Test Values | Watch For |
|:---|:---|:---|
| MSS Swing Length | 2, 3, 5 | Trade frequency vs quality |
| Displacement Body ATR | 0.5, 0.8, 1.2 | Signal frequency |
| Min Score | 4, 5, 6, 7 | Selectivity vs opportunity |
| TP1 R:R | 1.0, 1.5, 2.0 | Win rate vs average win |
| Risk % | 0.5, 1.0, 2.0 | Drawdown scaling |

### Phase 4: Walk-Forward Analysis
1. Optimize on first 70% of data (in-sample)
2. Test on remaining 30% (out-of-sample)
3. Results should be CONSISTENT, not identical
4. If OOS performance collapses → you are overfitting

## Anti-Overfitting Guidelines

### DO
- Test over multiple market regimes (trending, ranging, volatile, quiet)
- Use at least 6 months of data
- Keep parameter changes minimal
- Focus on consistency, not peak performance
- Compare performance across NY, London, Asia sessions separately

### DO NOT
- Optimize all parameters simultaneously
- Chase the highest profit factor
- Use extreme parameter values
- Ignore drawdown in favor of net profit
- Trust results with fewer than 30 trades
- Assume past performance equals future results

## Key Metrics to Monitor

| Metric | Healthy Range | Warning |
|:---|:---|:---|
| Win Rate | 40-60% | >70% likely overfitting |
| Profit Factor | 1.3-2.5 | >3.0 likely overfitting |
| Max Drawdown | <15% | >25% excessive risk |
| Avg Win / Avg Loss | >1.5 | <1.0 poor R:R |
| Expectancy | >0 | Negative = losing system |
| Trades | >30 | <30 = insufficient sample |

## Performance by Setup Type

The dashboard tracks trades by session (NY vs London). Compare:
- Does the system work better in NY? (Expected — it's designed for NY)
- Does London session show consistent results? (If enabled)
- Are there specific hours that generate more/fewer trades?

## Commission & Slippage

Default settings:
- Commission: $0.50 per order (round-turn: $1.00)
- Slippage: 2 ticks

For realistic gold backtesting, consider:
- Spread: 0.3-0.5 points (accounted for via slippage)
- Commission varies by broker ($5-$15 per lot round-turn)

Adjust in strategy declaration if needed.

## Repainting Audit Checklist

Before trusting any backtest results:

- [x] All `request.security()` calls use `close[1]` + `lookahead_on`
- [x] `calc_on_every_tick = false`
- [x] `process_orders_on_close = false`
- [x] No `lookahead_on` without bar offset
- [x] Swing detection uses confirmed pivots (inherent lag)
- [x] MSS requires close confirmation by default
- [x] No future-bar references in any calculation
- [x] 1M data from `request.security_lower_tf()` is current-bar only

**Known confirmation delay:** 15M data is always 1 completed bar behind (intentional for anti-repainting). This means bias updates with a 15-minute lag, which is acceptable for directional context.
