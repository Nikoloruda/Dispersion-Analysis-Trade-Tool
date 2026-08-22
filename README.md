# Dispersion-Analysis-Trade-Tool

## Overview

This tool analyzes **dispersion trades** — bets on whether an index's implied 
correlation is priced too high or too low relative to how its constituents 
actually move together.

**What it does:**
- Pulls live index and single-name option data (S&P 500 sector ETFs + TSX via 
  the Montreal Exchange) and inverts Black-Scholes to get implied vol
- Computes cap-weighted implied correlation from the spread between index vol 
  and constituent vol
- Compares that to realized correlation over the same lookback window
- Ranks sectors by implied-vs-realized spread to flag where dispersion looks 
  mispriced
- Outputs a trade ticket: direction (long/short dispersion), ATM straddle 
  legs, vega-neutral sizing, thesis, and risk caveats

**Validation:**
- Correlation-recovery test reproduces known correlations to ~1e-16
- Deep-ITM options excluded (zero vega → implied vol not recoverable there)
- Realized correlation sampling error (~0.05 over 60 days) used to flag which 
  spreads are noise vs. signal

**Sample results:** S&P Energy sector showed a 0.648 implied vs. 0.582 
realized correlation (55-day lookback); TSX-wide dispersion (XIU) was 0.083 
implied vs. 0.076 realized — essentially fairly priced.
