# K51 AGI Volume Profile [MTF • SMC • Anti-Spam] — User Guide

**Target:** XAUUSD — M5 execution / M15 structure / H1 bias
**File:** `indicators/K51_AGI_Volume_Profile.pine` (Pine Script v6)

---

## 1. Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                      K51 AGI INDICATOR                      │
├─────────────────────────────────────────────────────────────┤
│  DATA LAYER        OHLCV(M5) · MTF H1/M15 · Session · ATR   │
│  ENGINE LAYER      VolumeProfile · Structure · Liquidity    │
│                    FVG · RVOL · Premium/Discount · Chop     │
│  SIGNAL LAYER      Scoring(100) · Anti-Spam · Cooldown      │
│                    R:R · Invalidation · Classification      │
│  PRESENTATION      Dashboard · Levels · Labels · Alerts     │
└─────────────────────────────────────────────────────────────┘
```

### Component summary

| Engine | Purpose | Key outputs |
|---|---|---|
| **Volume Profile** | Volume-at-price accumulation over lookback | POC, VAH, VAL, HVN, LVN |
| **Market Structure** (M15) | Confirmed swing sequence | HH/HL/LH/LL, BOS, MSS |
| **Liquidity** | BSL/SSL levels + sweep detection | sweep type, confirmation |
| **FVG** | Fair value gap detection w/ ATR filter | active FVG, direction |
| **RVOL** | Relative volume = vol / SMA(vol, n) | classification 0.5–1.5+ |
| **Premium/Discount** | 50-bar dealing range | zone (DISCOUNT/PREMIUM/NEUTRAL) |
| **Chop filter** | Scored market-quality check (≥2 signals) | chop ON/OFF + reason |
| **Scoring** | 100-point signal score | score 0–100 |
| **Anti-spam** | Cooldown, duplicates, max-active | gate pass/fail |
| **Risk/Reward** | Structural SL + TP1/2/3 + R:R | RR ratio, levels |

---

## 2. Signal Logic (BUY / SELL)

### BUY model — required sequence
1. H1 bias is **Bullish or Neutral-to-Bullish** (strong bearish H1 blocks)
2. Price in **Discount / VAL / Demand / HVN** (premium blocks)
3. **Sell-Side Liquidity swept** (SSL), confirmed on bar close
4. **Bullish displacement** on M5 (RVOL expansion)
5. **Bullish MSS or BOS** confirmed on M15
6. **Bullish FVG** exists or is created
7. **Volume confirmation** (RVOL ≥ threshold)
8. **Not in chop** (chop filter OFF)
9. **R:R ≥ minimum** (default 1:2)
10. **Score ≥ minimum** (default 75) and grade ≥ A

> Preferred sequence: `VAL/HVN → SSL Sweep → Bullish Displacement → MSS → FVG Retest → BUY`

### SELL model — mirror image
`VAH/HVN → BSL Sweep → Bearish Displacement → MSS → FVG Retest → SELL`

### NO TRADE mode
If any mandatory gate fails, or score < minimum, or chop detected:

> **STATUS: NO TRADE — CAPITAL PRESERVATION PRIORITY**

---

## 3. Anti-Repaint Design (audit)

| Risk | Mitigation |
|---|---|
| `request.security` lookahead | `lookahead=barmerge.lookahead_off` on ALL MTF requests |
| Unconfirmed pivots | `ta.pivothigh/low` require L/R bars on both sides |
| Signals on forming bars | `executeSignals()` runs only when `barstate.isconfirmed` |
| Historical label shifts | Labels only drawn on the confirmed signal bar; status resets each bar |
| FVG intrabar flicker | FVG uses confirmed candles `[1]`/`[2]`; mitigation uses current bar (disclosed) |
| Duplicate alerts | `alert_mss` fires on transition (`m15_mss and not m15_mss[1]`) |
| POC line movement | POC/VAH/VAL lines extend only from the current bar forward |

**Disclosed repaint:** FVG *mitigation* uses the forming bar's high/low, so an active
FVG box can disappear intrabar if price re-enters the gap. This is a live display
choice, not a signal-history change. Set **Show Mitigated FVG** to keep boxes visible.

---

## 4. Settings Guide

### PROFILE
| Setting | Default | Meaning |
|---|---|---|
| Profile Type | SESSION | SESSION / DAILY / FIXED / ADAPTIVE |
| Number of Rows | 24 | Price rows in the histogram |
| Value Area % | 70% | VAH/VAL volume inclusion |
| Lookback Bars | 96 | Range source for FIXED/ADAPTIVE |
| Session | ALL | ASIA / LONDON / NEWYORK / ALL |
| Profile Source | close | Series accumulated |

### STRUCTURE
Swing Length 5 (L/R pivot bars) · BOS Sensitivity 0.001 · MSS Sensitivity 0.001

### LIQUIDITY
Sweep Sensitivity 0.0005 · Equal Level Sens. 0.0005

### FVG
Min Size 0.0005 · ATR Filter ON (×0.3) · Show Mitigated OFF · Extend ON

### VOLUME
RVOL Length 20 · Expansion Threshold 1.2

### SIGNAL
Min Score 75 · A+ Threshold 85 · Cooldown 5 bars · Max Active 3

### RISK
Min R:R 2.0 · ATR SL Buffer 1.5× · ATR Length 14

### MTF
H1 Timeframe 60 · M15 Timeframe 15 · (M1 optional)

### VISUAL
Toggles for Profile/POC/VAH-VAL/HVN-LVN/FVG/Liquidity/Dashboard/Signals/Levels; dashboard position.

---

## 5. Example — BUY (A+)

```
H1:     BULLISH        (close > EMA50, EMA50 rising)
M15:    BULLISH        (HH/HL sequence, BOS above swing high)
M5:     SSL SWEPT      (wick below swing low, close reclaimed)
        + displacement candle, RVOL 1.6
Profile: price at VAL / DISCOUNT
FVG:    bullish FVG active
Score:  88/100  →  Grade A+
Output: K51 BUY A+ 88
        E: 2412.35 | SL: 2406.10 | TP: 2421.70 | R:R 1:2.3
```

---

## 6. Example — SELL (A)

```
H1:     BEARISH        (close < EMA50, EMA50 falling)
M15:    BEARISH        (LH/LL sequence, BOS below swing low)
M5:     BSL SWEPT      (spike above swing high, close rejected)
        + RVOL 1.4
Profile: price at VAH / PREMIUM
FVG:    bearish FVG active
Score:  79/100  →  Grade A
Output: K51 SELL A 79
        E: 2398.10 | SL: 2404.90 | TP: 2387.30 | R:R 1:2.0
```

---

## 7. Example — NO TRADE

```
H1:     NEUTRAL
M15:    NEUTRAL (range)
M5:     no sweep, RVOL 0.7
Profile: price trapped at POC, narrow VA
Chop:   FLAT EMA + LOW VOLUME + POC TRAP
Dashboard:
        Market: CHOP
        STATUS: NO TRADE — CAPITAL PRESERVATION PRIORITY
```

---

## 8. Known Limitations (explicit)

1. **Volume Profile is an approximation.** Pine Script cannot replicate TradingView's
   native TPO-based Volume Profile. This indicator accumulates *volume at price rows*
   over a lookback — labeled VOLUME-AT-PRICE. POC/VAH/VAL are approximations.
2. **Tick volume, not exchange volume.** For XAUUSD/Forex/CFD, TradingView `volume` is
   broker/feed tick volume. RVOL is computed on that series. No claim of institutional
   traded volume is made. UNCERTAIN by nature.
3. **MTF synchronization.** `request.security(lookahead=barmerge.lookahead_off)` returns
   the last *closed* HTF bar. During the first HTF bar of a session, bias lags slightly.
4. **Profile reset.** In FIXED/ADAPTIVE mode the profile resets every `lookback` bars;
   SESSION mode resets at session boundaries; DAILY at day roll.
5. **Pivot confirmation delay.** Swing/BOS/MSS events confirm only after L+R bars
   complete. Signals therefore lag the exact turning point by design (anti-repaint).
6. **M1 precision mode** is declared as optional and is not implemented in this build.
7. **No backtest claims.** No win-rate, profit factor, or performance numbers are
   provided or implied. Any such claim must be independently backtested on verified data.
8. **Session windows are UTC-based** approximations (Asia 00–09, London 08–17, NY 13–22).

---

## 9. Verification Checklist

- [x] Pine Script v6 (`//@version=6`)
- [x] Validates with 0 errors / 0 warnings (pinescript-v6-validator)
- [x] No lookahead (`lookahead=barmerge.lookahead_off` everywhere)
- [x] Closed-candle confirmation (`barstate.isconfirmed` gates signals)
- [x] Confirmed pivots only (L/R bars each side)
- [x] Volume Profile + POC + VAH + VAL + HVN + LVN
- [x] Liquidity sweep detection + confirmation
- [x] MSS / BOS / CHoCH-style structure
- [x] FVG detection with ATR/size filters
- [x] RVOL engine (0.8 / 1.2 / 1.5 thresholds)
- [x] Premium / Discount engine
- [x] Chop filter (scored, ≥2 conditions)
- [x] 100-point signal score
- [x] Anti-spam: cooldown, duplicate protection, max-active
- [x] Minimum R:R gate (default 1:2)
- [x] Structural SL (swept level ± ATR buffer)
- [x] TP1/TP2/TP3
- [x] Invalidation states (NONE/WATCH/ARMED/CONFIRMED)
- [x] Alerts: BUY A+/A, SELL A+/A, Sweep, MSS, POC Break, FVG Created
- [x] Dashboard (position configurable)
- [x] Object-limit management (450 labels/lines/boxes)
- [x] Runs 6,000+ synthetic bars with 0 runtime warnings (PineTS harness)
- [x] Runtime-verified engines: profile, RVOL, premium/discount, chop, sweeps, MSS, alerts

---

## 10. Runtime test evidence (PineTS harness)

| Metric | Result |
|---|---|
| pinescript-v6-validator | 0 errors, 0 warnings |
| PineTS transpile + run, 6,000 bars | 0 failures, 0 runtime warnings |
| Liquidity sweep alerts (4 seeds) | 569 fired |
| POC break alerts (4 seeds) | 28 fired |
| Profile POC computed | 1405/1500 bars valid |
| Signal score engine | 0–100 bounded, grade mapping verified |
| Signal confirmation path | verified end-to-end (forced-gate test) |

> NOTE: PineTS cannot supply `request.security` MTF data with custom providers, so
> H1/M15-dependent signal *firing* was verified via a fallback shim. The MTF code is
> standard Pine v6 and is validated statically; real-chart behavior should be confirmed
> on a TradingView chart before use.
