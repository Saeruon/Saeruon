# Saeruon

## K51 AGI Volume Profile [MTF • SMC • Anti-Spam]

A professional-grade TradingView indicator for XAUUSD (M5 execution / M15 structure / H1 bias).

### Files

| File | Description |
|---|---|
| `indicators/K51_AGI_Volume_Profile.pine` | **The indicator** — Pine Script v6, single file, ready to paste into TradingView |
| `docs/ARCHITECTURE.md` | System architecture and design decisions |
| `docs/USER_GUIDE.md` | Signal logic, settings guide, examples, limitations, verification checklist |

### Quick start

1. Open TradingView → Pine Editor
2. Paste the full contents of `indicators/K51_AGI_Volume_Profile.pine`
3. Add to chart on **XAUUSD, M5**
4. Default settings are tuned for M5 execution / M15 structure / H1 bias

### Design principles

- **Evidence > Opinion** — every signal requires confirmed structure + liquidity + volume
- **Risk control > aggressive profit** — minimum R:R 1:2 gate, structural stops
- **Fewer signals + higher quality** — score ≥ 75 (A grade) required for main arrows
- **No repaint** — closed-candle confirmation, `barstate.isconfirmed`, `lookahead=barmerge.lookahead_off`
- **No trade is a valid output** — chop/insufficient conditions display
  `STATUS: NO TRADE — CAPITAL PRESERVATION PRIORITY`

### Important limitations (see USER_GUIDE §8)

- Volume Profile is a **volume-at-price approximation**, not a TPO Market Profile
- XAUUSD/Forex `volume` is **broker tick volume**, not exchange volume
- No backtest/win-rate claims are made
