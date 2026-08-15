# K51 AGI Volume Profile [MTF • SMC • Anti-Spam] — Architecture

## 1. System Overview

A professional-grade TradingView indicator combining Volume Profile analysis with
ICT/SMC market-structure principles. Designed for **XAUUSD — M5 execution / M15
structure / H1 bias**.

Primary directive: **fewer signals + higher quality + clear invalidation**.
If no valid setup exists, the indicator says `NO TRADE — CAPITAL PRESERVATION PRIORITY`.

## 2. Layered Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     K51 AGI INDICATOR                       │
├─────────────────────────────────────────────────────────────┤
│  DATA LAYER      OHLCV (M5) · MTF H1/M15 (request.security) │
│                  Session UTC windows · ATR · RVOL           │
├─────────────────────────────────────────────────────────────┤
│  ENGINE LAYER    VolumeProfile · MarketStructure(M15)       │
│                  Liquidity(BSL/SSL+sweep) · FVG · RVOL      │
│                  Premium/Discount · ChopFilter · Regime     │
├─────────────────────────────────────────────────────────────┤
│  SIGNAL LAYER    100-pt Scoring · Anti-Spam · Cooldown      │
│                  R:R gate · Grade (WEAK/SETUP/A/A+)         │
│                  Invalidation · CONFIRMED state             │
├─────────────────────────────────────────────────────────────┤
│  PRESENTATION    Dashboard (var table) · POC/VAH/VAL lines  │
│                  FVG boxes · Sweep labels · Signal labels   │
│                  8 alertconditions                          │
└─────────────────────────────────────────────────────────────┘
```

## 3. Engine Details

### 3.1 Volume Profile Engine (approximation)
- **Method:** divides the profile range into `prof_rows` (default 24) price rows and
  accumulates bar volume into the nearest row.
- **POC:** row with maximum accumulated volume.
- **VAH/VAL:** expand from the POC row until `Value Area %` (default 70%) of volume
  is included on each side. The VAL loop iterates downward via an ascending counter
  (`idx_from_poc = poc_idx … 0`) — chosen deliberately to avoid `to 0 by -1`, which
  transpiles to an infinite loop in some Pine runtimes when the POC sits at row 0.
- **HVN/LVN:** a row is an HVN when its volume is ≥ 1.8× the average of its neighbors
  and ≥ 30% of max volume; LVN when ≤ 0.5× neighbors and ≤ 20% of max volume.
- **Reset:** session boundary (SESSION), day roll (DAILY), or every `lookback` bars
  (FIXED/ADAPTIVE). DAILY profiles use the previous 96 bars.
- **LIMITATION:** volume-at-price approximation, NOT a TPO market profile (see §8).

### 3.2 Market Structure Engine (M15)
- `ta.pivothigh/low(m15_high/low, L, R)` with `struct_swing_len` (default 5/5).
- Swing sequence classified as HH/HL (bullish) or LH/LL (bearish).
- **BOS:** M15 close beyond the last confirmed swing ± sensitivity.
- **MSS:** BOS acts as the trigger event. BOS/MSS reset when a new swing forms.
- All pivot-based logic uses only confirmed bars (L+R bars each side) — no repaint.

### 3.3 Liquidity Engine
- **BSL** = last swing high (capped with previous-day high); **SSL** = last swing low
  (floored with previous-day low). Daily levels use `high[1]`/`low[1]` applied outside
  `request.security` to keep the MTF series clean.
- **Sweep:** price takes the level out AND closes back beyond it
  (`high ≥ BSL and close < BSL` → BSL swept; `low ≤ SSL and close > SSL` → SSL swept).
- Confirmation via `barstate.isconfirmed` inside the detector. Recomputed every bar
  (no `var` persistence) so a sweep is only true on the bar it happens.

### 3.4 FVG Engine
- Bullish: `low[1] > high[2]`; Bearish: `low[2] > high[1]` (confirmed candles).
- Filters: minimum size + optional ATR relation (`ATR × 0.3` default).
- Mitigation: price re-entering the gap deactivates the box (uses forming bar —
  disclosed as live display behavior).

### 3.5 RVOL Engine
`RVOL = volume / ta.sma(volume, rvol_length)` (default 20).
Classification: <0.5 VERY WEAK · <0.8 WEAK · <1.2 NORMAL · <1.5 EXPANSION · ≥1.5 STRONG.
Used only as confirmation, never as a standalone trigger.

### 3.6 Premium / Discount Engine
50-bar dealing range; `pct = (close − low)/(high − low)`.
<30% DISCOUNT (buy preference), >70% PREMIUM (sell preference), else NEUTRAL.

### 3.7 Chop Filter (scored)
Six independent conditions (flat EMA, low ATR, low volume, narrow VA, POC trap,
long wicks). **Chop requires ≥ 2 conditions agreeing** — a single soft signal cannot
block trading. Reason string lists the active conditions for the dashboard.

### 3.8 Signal Scoring (100 points)

| Component | Max | Notes |
|---|---|---|
| H1 Bias Alignment | 15 | 15 aligned, 7 neutral, 0 conflict |
| Volume Profile Zone | 20 | 20 discount/premium, 10 neutral |
| Liquidity Sweep | 20 | 20 confirmed, 10 detected-unconfirmed |
| MSS / BOS | 15 | M15 structure shift; partial 7 for M5 |
| FVG | 10 | active FVG in trade direction |
| Relative Volume | 10 | 10 if RVOL ≥ 1.5, else 5 if ≥ threshold |
| VWAP/EMA Alignment | 5 | price vs EMA20/EMA50 |
| Session Confirmation | 5 | active session or ALL |

### 3.9 Anti-Spam
- Cooldown counter (default 5 bars) reset on each confirmed signal.
- Duplicate protection: same-direction active signal blocks new one.
- Max active signals (default 3), expired after 50 bars.
- Status lifecycle: `NONE → WATCH → ARMED → CONFIRMED`; resets each bar.

### 3.10 Risk / Reward
- BUY SL below swept SSL (minus ATR buffer); SELL SL above swept BSL (plus ATR buffer).
- TP1 = 1:1.5 · TP2 = 1:2 · TP3 = 1:3 (runner/liquidity target).
- Gate: R:R must be ≥ `risk_min_rr` (default 1:2), else NO TRADE.

## 4. Data Flow & Timing

1. MTF data arrives with `lookahead=barmerge.lookahead_off` — always the last CLOSED
   HTF bar, so no future leakage.
2. Engines compute on the current (possibly forming) bar, but **signals are only
   emitted on `barstate.isconfirmed`**.
3. Drawing happens every bar; labels for signals are placed only on the confirmed bar
   and status resets, so historical signals never move.

## 5. Anti-Repaint / Lookahead Audit

| Checkpoint | Result |
|---|---|
| `request.security(…, lookahead=barmerge.lookahead_off)` | ✅ all MTF requests |
| `barstate.isconfirmed` gates `executeSignals()` | ✅ |
| Pivots require L+R bars each side | ✅ |
| No `plot`/`bgcolor` outside global scope | ✅ |
| Alert transitions (`m15_mss and not m15_mss[1]`) | ✅ no repeated alerts |
| FVG mitigation uses forming bar | ⚠️ disclosed (live display) |
| No `ta.*` inside conditionals (history gaps) | ✅ computed unconditionally |
| Table created once (`var table`) | ✅ no per-bar object leak |

## 6. Performance & Object Management

- Object arrays capped at 450 labels / 450 lines / 450 boxes; oldest deleted first.
- Profile loops bounded by row count (≤ `prof_rows`); the whole profile block is
  guarded by an array-size check before any `array.get`.
- Duplicate-detection loops guarded by `array.size(...) > 0`.
- Dashboard table created once via `var table` and updated in place.

## 7. Runtime Verification (PineTS harness)

- pinescript-v6-validator: **0 errors, 0 warnings**.
- 6,000 synthetic bars across 4 seeds: **0 runtime errors, 0 warnings**.
- Engines verified firing: liquidity sweeps (569 alerts), POC breaks (28), MSS,
  premium/discount, RVOL, profile POC/VAH/VAL.
- Signal confirmation path verified end-to-end with a forced-gate test (scores
  0–100 bounded, grades map correctly, CONFIRMED state reached).
- **Harness limitation:** PineTS `request.security` with custom providers returns NA;
  MTF-dependent signal firing was verified via an M5-fallback shim. Standard Pine v6
  MTF code is statically validated and should be confirmed on a live TradingView chart.

## 8. Known Limitations (explicit, non-negotiable)

1. Volume Profile is a **volume-at-price approximation** — not TPO. Clearly labeled.
2. XAUUSD/Forex/CFD volume is **broker tick volume** — never claim exchange volume.
3. No fabricated backtest results, win rates, or performance numbers.
4. Session windows are UTC approximations.
5. M1 precision mode: optional, not implemented in this build.
6. Any claim not directly verifiable from the chart is marked UNCERTAIN/ASSUMPTION.
