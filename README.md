# XAUUSD Professional Indicator

**Institutional Grade Non-Repainting Indicator for Gold Trading**

![MT5 Indicator](https://img.shields.io/badge/Platform-MetaTrader%205-blue)  
![Language](https://img.shields.io/badge/Language-MQL5-orange)  
![Version](https://img.shields.io/badge/Version-3.50-green)  
![Optimized for](https://img.shields.io/badge/Optimized%20for-XAUUSD-gold)  
![License](https://img.shields.io/badge/License-Free%20for%20personal%20use-lightgrey)

## Overview

**XAUUSD Professional Indicator** is a fully optimized, institutional-grade custom indicator built **exclusively for Gold (XAUUSD)** trading.

It uses **4 distinct market regimes** with adaptive strategies, multi-timeframe confirmation, dynamic support/resistance levels, and volume analysis — all with **100% non-repainting** signals.

Features a premium real-time dashboard showing current regime, confidence, active strategy, signal history, and market conditions.

## Features

- **4 Adaptive Market Regimes**:
  - Strong Trend
  - Ranging
  - High Volatility
  - Low Liquidity (No-Trade Zone)

- **Regime-Specific Strategies**:
  - Trend: Pullback entries
  - Range: S/R bounces
  - Volatility: Momentum bursts
  - Low Liquidity: Signal suppression

- **100% Non-Repainting** signals (confirmed on bar close)
- **Multi-Timeframe Confirmation** (H4 default)
- **Dynamic Support & Resistance** with touch counting
- **Volume Spike** detection and filtering
- **Session-Based Filtering** (London & NY focus)
- **Premium Dashboard** showing:
  - Current regime & confidence
  - Active strategy
  - Expected next signal
  - Entry zone
  - No-trade conditions
  - Last 5 signal results
  - Real-time spread & ATR

- **Smart Alerts** (popup, sound, push, email)

## Visual Elements

| Element              | Symbol/Color                 | Meaning                                    |
|----------------------|------------------------------|--------------------------------------------|
| Buy Signal           | Lime upward arrow            | High-confidence long entry                 |
| Sell Signal          | Red downward arrow           | High-confidence short entry                |
| Trend Zone Upper     | DodgerBlue dotted line       | Dynamic upper trend channel                |
| Trend Zone Lower     | DodgerBlue dotted line       | Dynamic lower trend channel                |
| Regime Zones         | Colored background rectangles| Visual market regime periods               |
| S/R Levels           | Horizontal lines + labels    | Dynamic support/resistance with strength   |
| Volume Spikes        | Blue markers                 | Significant volume surge                   |

## Installation

1. Download `XAUUSD_Professional_Indicator.mq5`
2. Open MetaTrader 5 → File → Open Data Folder
3. Navigate to `MQL5/Indicators/`
4. Copy the `.mq5` file into this folder
5. Restart MT5 or refresh Navigator
6. Apply to **XAUUSD** chart (recommended timeframes: M30, H1, H4)

## Input Parameters

### Regime Detection
- ADX Period & Levels
- ATR Period & Spike Multiplier
- Volume Average & Spike Multiplier

### Signal Generation
- Fast/Slow EMA periods
- Trend MA (200 SMA)
- RSI & Stochastic settings

### Multi-Timeframe
- Higher timeframe (default H4)
- Enable MTF confirmation

### Support/Resistance
- Swing lookback
- Minimum touches
- Zone width (ATR-based)

### Session Filter
- London & NY session hours
- Avoid low liquidity sessions

### Visual Settings
- Show/hide dashboard, zones, S/R, volume spikes
- Custom colors

### Alert Settings
- Enable popup, sound, push, email
- Custom sound file

## Usage Recommendations

- **Primary instrument**: XAUUSD only (optimized parameters)
- **Best timeframes**: M30, H1, H4
- **Key sessions**: London open through NY close
- Wait for **arrow signals** + dashboard confirmation
- Pay attention to:
  - **Regime** (Strong Trend = best for pullbacks)
  - **Confidence** (>70% ideal)
  - **No-Trade Conditions** (avoid low liquidity)
- Use dynamic **S/R levels** for entries
- Monitor **last 5 signals** for performance

## Author

© Copyright by **M4DI~UciH4**  
GitHub: https://github.com/RizkyEvory

## Disclaimer

This indicator is provided for educational and personal use only.  
It is specifically optimized for XAUUSD — results may vary on other symbols.  
No guarantee of profitability. Trading involves significant risk.  
Use proper risk management.

---

**Trade Gold like a professional. Know the regime. Trade the edge.** 🥇
