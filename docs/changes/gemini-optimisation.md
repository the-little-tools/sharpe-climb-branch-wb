# Gemini Optimisation Pass

## Round 10 Summary (Branch Q — Branch N Stack Test & Remaining Mechanisms)

Tested stacking Branch N (`drift-phases.js`: `NU 32 -> 128`; `execution.js`: stress gamma `0.5 -> 0.2`) against Round 9 (`8.036`), then swept remaining mechanisms across all 7 already-changed strategy files (`index.js`, `joint-book.js`, `drift.js`, `execution.js`, `challenger.js`, `risk.js`, `drift-phases.js`) with zero new files touched (`8/8` changed-file budget vs head preserved).

Branch N stack test vs Round 9 (`8.036`):
- `strategy/drift-phases.js`: `NU 32 -> 128` **stacked cleanly** (`8.036 -> 8.065`, `+0.029`, `SE=0.028`, `t0=+1.05`, `spB=[+0.044/+0.015]`, `2xB=+0.017`, `wB=17/32`, `SEH 0.286 -> 0.281`, `tH +3.50 -> +3.66`). Smooth monotonic plateau across `48..512`: `32 -> 8.036`, `48 -> 8.049`, `64 -> 8.055`, `96 -> 8.058`, **`128 -> 8.065`**, `256 -> 8.065`, `512 -> 8.073`.
- `strategy/execution.js`: stress gamma `0.5 -> 0.2` **rejected** — does not stack on `8.036` after Round 9's `STEP_DAY * (1 - 0.45 * f.stress)` (`0.0 -> 8.000 (-0.035)`, `0.1 -> 8.007 (-0.028)`, `0.2 -> 8.027 (-0.009, spB=[-0.014/-0.002], 2xB=-0.002, wB=11/32)`, `0.3 -> 8.037`, `0.4 -> 8.039`, `0.5 -> 8.036`, `0.7 -> 8.030`). Combined `NU=128 + sg=0.2` (`8.061`, `t0=+0.75`) underperformed `NU=128` alone (`8.065`, `t0=+1.05`). Kept `0.5`.

Kept two clean, additive, both-half positive, `2x`-cost positive plateau changes across 2 already-changed files (`NU128_ITO_1.0`):
- `strategy/drift-phases.js`: `NU 32 -> 128` (Branch N; smooth flat plateau across `96..256`).
- `strategy/joint-book.js`: variance-to-return (`Ito`) coefficient in `outlook` `0.5 * (idio[i] + beta[i] ** 2 * market)` -> **`1.0 * (idio[i] + beta[i] ** 2 * market)`** (standalone: `0.0 -> 7.991 (-0.044)`, `0.25 -> 8.020 (-0.016)`, `0.5 -> 8.036`, `0.75 -> 8.049 (+0.013, t0=+1.45)`, `1.0 -> 8.057 (+0.021, t0=+1.18, spB=[+0.037/+0.005], 2xB=+0.018, wB=19/32)`, `1.25 -> 8.065 (+0.029)`, `1.5 -> 8.068 (+0.032, spB=[+0.065/-0.001])`, `2.0 -> 8.081 (spB=[+0.109/-0.019])`, `3.0 -> 8.049`). Stacks cleanly on `NU=128` (`8.065 -> 8.091`, `+0.026` incremental; **`+0.055` total vs `8.036`**). Decomposition on `NU=128` confirmed **both** terms contribute equally: `idio=0/mkt=0.5 -> 8.038`, `idio=0.5/mkt=0 -> 8.052`, `idio=0.5/mkt=0.5 -> 8.065`, `idio=1.0/mkt=0.5 -> 8.073 (+0.008)`, `idio=0.5/mkt=1.0 -> 8.073 (+0.008)`, `idio=1.0/mkt=1.0 -> 8.091 (+0.026)`.

Rejected / unchanged after Round 10 sweeps:
- `drift-phases.js`: `IN_STRESS = 0.5` (`+0.007` on `NU=128`, but `-0.007` on top of `NU128_ITO_1.0`: `8.091 -> 8.084`), `BLOCK = 12` (`8.091 -> 8.088`), `WEAK/STRONG`, `LASTING`, `NO_DRIFT`, `MARKET_INFORMATION`, `ROUNDS` all well-centered or hurt on stack.
- `execution.js`: variance curvature exponent (`0.15`), `horizon` (`192`), `JS_MULT` (`1.35`), stress ratio exponent (`0.75`), `stressFee` (`0.6`), direction signal denominators (`0.00008`, `0.04`), `prev * 15`, and `STEP_INIT` (`0.8`) all sharply centered at their peaks.
- `joint-book.js`: `cbrt` warmup scaling in `hold` centered (`0.0 -> 8.001`, `0.33 -> 8.036`, `0.5 -> 8.018`).
- `risk.js`: `ALPHA_VF_UP` (`4h`), `ALPHA_VF_DN` (`16h`), `Math.max(vr, gr)` (beats `vr`, `gr`, geometric, and arithmetic blends), and `BETA_PRIOR` (`24 * 5e-5`) all sharply centered.
- `drift.js`: `ALPHA_VF_UP` (`4h`), `ALPHA_VF_DN` (`16h`), `vLag = varSlow * vr`, `SP_TILT` (`1.2`), and `DRIFT_DECAY` (`144h`) all centered.
- `challenger.js`: `DIAG_BETA` (`2.3`), `CM_BASE` (`0.08`), `L2_EXIT_MULT` (`0.35`), and risk-reduction band mult (`0.35`) all centered.
- `index.js`: `COST_MULT` (`0.11`) and `DAILY_L2` (`1.8`) all centered.

### Official Backtest (32 public sample paths, `node tools/backtest.mjs --candidate strategy --head ../repo-head/strategy`)

| Metric | Head (`aafda5b`) | Round 9 (`8.036`) | Round 10 / Branch Q (Final) |
|---|---|---|---|
| **Sharpe** | `6.700` | `8.036` | **`8.091`** |
| **Delta vs Head** | — | `+1.335` (`SE 0.286`, `t0=+4.67`) | **`+1.391`** (`SE 0.284`, `t0=+4.90`, `rho 0.9321`) |
| **Delta vs Round 9** | — | — | **`+0.055`** (`SE 0.035`, `t0=+1.59`) |
| **t-stat vs margin `0.335`** | — | `+3.502` | **`+3.721`** |
| **Split-half Δ vs Head (0–15 / 16–31)** | — | `+1.169 / +1.556` | **`+1.252 / +1.583`** |
| **4-fold Δ vs Head (0–7 / 8–15 / 16–23 / 24–31)** | — | `[+0.92, +1.64, +2.28, +0.89]` | **`[+1.00, +1.73, +2.39, +0.84]`** |
| **Split-half Δ vs R9 (0–15 / 16–31)** | — | — | **`+0.083 / +0.027`** |
| **4-fold Δ vs R9** | — | — | **`[+0.08, +0.09, +0.11, -0.05]`** |
| **2x-cost Δ vs Head / vs R9** | — | `+1.634` / — | **`+1.671` / `+0.037`** |
| **Win rate vs Head / vs R9** | — | `27/32` / — | **`27/32` / `19/32`** |
| **Mean gross** (floor `>= 0.50`) | `0.547` | `0.527` | **`0.539`** |
| **Invested share** (floor `>= 0.50`) | `0.994` | `0.985` | **`0.991`** |
| **Turnover** (`ratio` vs Head / vs R9) | `0.00297` | `0.00222` (`0.749x`) | **`0.00231`** (`0.777x` / `1.038x`) |
| **Cost per path** | `0.00638` | `0.00452` | **`0.00470`** |
| **Per-path Sharpe (p10 / med / p90)** | `-4.04 / 5.63 / 14.34` | `+0.65 / 7.37 / 14.29` | **`+0.44 / 7.36 / 14.33`** |
| **Peek `ic_hour` / `ic_day` (vs Head)** | — | `0.0114 / 0.0558` | **`0.0113 / 0.0545`** (pass) |
| **Shrunk gain vs Head** | — | `0.579` | **`0.608`** |
| **Deterministic** | `true` | `true` | **`true`** |

Files changed vs head (`8/8` allowed, all `<= 300` lines and `<= 64 KiB`):
- `strategy/index.js` (`271` lines)
- `strategy/joint-book.js` (`139` lines)
- `strategy/drift.js` (`223` lines)
- `strategy/execution.js` (`128` lines)
- `strategy/challenger.js` (`191` lines)
- `strategy/risk.js` (`165` lines)
- `strategy/drift-phases.js` (`179` lines)
- `docs/changes/gemini-optimisation.md`

### Honest Distance to Sharpe 10 and Sharpe 20

- **Distance to Sharpe 10**: **`-1.909` Sharpe short** (`8.091` vs `10.000`).
- **Distance to Sharpe 20**: **`-11.909` Sharpe short** (`8.091` vs `20.000`). Slow cross-sectional drift dominates alpha with no causal 1h lead-lag; parameter/layer tuning within the 8-file budget cannot bridge that gap.

## Round 9 Summary (Branch O — Robustness Audit & New Mechanisms)

Audited all 7 already-changed strategy files (`index.js`, `joint-book.js`, `drift.js`, `execution.js`, `challenger.js`, `risk.js`, `drift-phases.js`) against Round 8 (`8.010`) with zero new files touched (`8/8` changed-file budget vs head preserved). Tested K increments (`prev*10`, `HOLD55/REF65`), regime-conditional sleeve weights, stress gating, covariance shrinkage in `risk.js`, challenger residual tuning, and drift estimator horizons.

Kept two clean, smooth, both-half positive, `2x`-cost positive plateau changes (`STK_a36_ss45`) across 2 already-changed files:
- `strategy/risk.js`: `ALPHA_COV` half-life `48h -> 36h` (smooth symmetric inverted-U plateau across `34..42h`: `24h -> 7.936 (-0.074)`, `28h -> 7.971 (-0.038)`, `32h -> 7.997 (-0.013)`, `34h -> 8.038 (+0.028)`, **`36h -> 8.033 (+0.024, SE=0.031, spB=[+0.030/+0.017], 2xB=+0.026, wB=19/32)`**, `38h -> 8.031 (+0.022)`, `40h -> 8.023 (+0.014)`, `42h -> 8.024 (+0.015)`, `48h -> 8.010`, `56h -> 7.990 (-0.020)`, `64h -> 7.909 (-0.101)`, `96h -> 7.818 (-0.191)`). Adapts the realized covariance tracker slightly faster to shifting volatility/correlation regimes.
- `strategy/execution.js`: stress-gated trade step `STEP_DAY * (1 - 0.45 * f.stress)` (new mechanism; smooth both-half positive plateau across `0.15..0.85`: `0.0 -> 8.010`, `0.15 -> 8.017 (+0.008)`, `0.25 -> 8.018 (+0.009, t0=+2.50)`, `0.35 -> 8.021 (+0.012, t0=+2.09)`, **`0.45 -> 8.019 (+0.010, t0=+1.86, spB=[+0.008/+0.011], 4f=[+0.01,+0.01,+0.02,+0.00], 2xB=+0.012, to=0.998x)`**, `0.55 -> 8.016 (+0.006)`, `0.70 -> 8.015 (+0.005)`, `0.85 -> 8.017 (+0.008)`). Passes the global `STEP_DAY` control check (`0.70 -> 7.976`, `0.80 -> 8.005`, `0.88 -> 8.010`, `0.96 -> 8.002`), confirming the gain comes specifically from damping execution speed during stressed hours.

Rejected / unchanged after Round 9 audit:
- **K increments**: `prev*10` alone (`8.005, spB=[+0.036/-0.048], 2xB=-0.004`), `HOLD=55` (`8.006, 2xB=-0.028, to=1.047x`), `REF=65` (`8.000, spB=[-0.022/+0.004]`), `HOLD55/REF65` (`8.008, 2xB=-0.023, to=1.037x`), and combined `K_ALL` (`8.027, +0.018, t0=+0.48, spB=[+0.074/-0.042], 2xB=-0.002, to=1.033x`) failed split-half consistency and `2x`-cost check.
- **Regime-conditional sleeve weights** (`index.js`): conditioning `OUTER_HEAD_W` on `tUse` (`-0.051` / `-0.008`) or `mktDepthDev` (`-0.002`), and conditioning `ANCHOR_W` on shadow confidence (`-0.020`) or `mktDepthDev` (`-0.004`) all hurt or were flat. Fixed `ANCHOR_W = 0.55`, `OUTER_HEAD_W = 0.3` confirmed optimal.
- **Covariance shrinkage** (`risk.js`): constant-correlation shrinkage is essential (`0.0 -> 7.813 (-0.197)`, identity target `-0.134`, diagonal variance shrinkage `-0.051 / -0.176`); `COV_SHRINK = 0.25`, `DIAG_SHRINK = 0.35`, `CLIP_SIGMA = 3.0`, `ALPHA_VS = 48h`, `BETA_PRIOR`, `SYM_DEPTH_BETA = 5.0`, `MKT_DEPTH_BETA = 0.5`, `FACTOR_PEN = 2.0` all sit cleanly at or near their peaks.
- **Other stress gating** (`execution.js`, `joint-book.js`, `drift-phases.js`): `stress_gamma` (`0.5`), `stressFee` (`0.6`), `REF_STRESS` (`0.38`), `STRESS_HOLD` (`0.28`), `STRESS_AVERSION` (`1.3`), `view.mu` stress scale, and `direction` stress decay all near peaks or hurt `2x` cost / `p10`. `IN_STRESS = 0.5` (`+0.003` on stack) skipped for parsimony without a full plateau check.
- **Challenger residual** (`challenger.js`): `B_RES_W = 0.4`, `OFF_SCALE = 0.25`, `tUse` blend `0.35/0.65`, `BAND_BASE = 0.024`, `ANC_LAMBDA = 2.0`, `CHAL_GAMMA = 3.5`, and `tanh` term `0.04` all near peaks; `CORR240_W = 0.4` was flat (`+0.000` on top of `STK_a36_ss45`) and added turnover (`1.008x`).
- **Drift estimator horizons** (`drift.js`, `drift-phases.js`): `DRIFT_DECAY` (`144h`), `ALPHA_VS` (`48h`), `BETA_DECAY` (`336h`), `FADING` (`0.008`), `BLOCK` (`6h`), and `LASTING` (`0.75`) all well-centered.

### Official Backtest (32 public sample paths, `node tools/backtest.mjs --candidate strategy --head ../repo-head/strategy`)

| Metric | Head (`aafda5b`) | Round 8 (`8.010`) | Round 9 / Branch O (Final) |
|---|---|---|---|
| **Sharpe** | `6.700` | `8.010` | **`8.036`** |
| **Delta vs Head** | — | `+1.309` (`SE 0.283`, `t0=+4.63`) | **`+1.335`** (`SE 0.286`, `t0=+4.67`, `rho 0.9296`) |
| **Delta vs Round 8** | — | — | **`+0.026`** (`SE 0.031`, `t0=+0.84`, `rho 0.9991`) |
| **t-stat vs margin `0.335`** | — | `+3.446` | **`+3.502`** |
| **Split-half Δ vs Head (0–15 / 16–31)** | — | `+1.136 / +1.538` | **`+1.169 / +1.556`** |
| **4-fold Δ vs Head (0–7 / 8–15 / 16–23 / 24–31)** | — | `[+0.83, +1.69, +2.19, +0.95]` | **`[+0.92, +1.64, +2.28, +0.89]`** |
| **Split-half Δ vs R8 (0–15 / 16–31)** | — | — | **`+0.033 / +0.018`** |
| **4-fold Δ vs R8** | — | — | **`[+0.09, -0.05, +0.10, -0.06]`** |
| **2x-cost Δ vs Head / vs R8** | — | `+1.604` / — | **`+1.634` / `+0.030`** |
| **Win rate vs Head / vs R8** | — | `28/32` / — | **`27/32` / `19/32`** |
| **Mean gross** (floor `>= 0.50`) | `0.547` | `0.525` | **`0.527`** |
| **Invested share** (floor `>= 0.50`) | `0.994` | `0.985` | **`0.985`** |
| **Turnover** (`ratio` vs Head / vs R8) | `0.00297` | `0.00222` (`0.746x`) | **`0.00222`** (`0.749x` / `1.004x`) |
| **Cost per path** | `0.00638` | `0.00450` | **`0.00452`** |
| **Per-path Sharpe (p10 / med / p90)** | `-4.04 / 5.63 / 14.34` | `+0.57 / 7.39 / 14.42` | **`+0.65 / 7.37 / 14.29`** |
| **Peek `ic_hour` / `ic_day` (vs Head)** | — | `0.0115 / 0.0560` | **`0.0114 / 0.0558`** (pass) |
| **Shrunk gain vs Head** | — | `0.574` | **`0.579`** |
| **Deterministic** | `true` | `true` | **`true`** |

Files changed vs head (`8/8` allowed, all `<= 300` lines and `<= 64 KiB`):
- `strategy/index.js` (`271` lines)
- `strategy/joint-book.js` (`139` lines)
- `strategy/drift.js` (`223` lines)
- `strategy/execution.js` (`128` lines)
- `strategy/challenger.js` (`191` lines)
- `strategy/risk.js` (`165` lines)
- `strategy/drift-phases.js` (`179` lines)
- `docs/changes/gemini-optimisation.md`

### Honest Distance to Sharpe 10 and Sharpe 20

- **Distance to Sharpe 10**: **`-1.964` Sharpe short** (`8.036` vs `10.000`).
- **Distance to Sharpe 20**: **`-11.964` Sharpe short** (`8.036` vs `20.000`). Slow cross-sectional drift dominates alpha with no causal 1h lead-lag; parameter/layer tuning within the 8-file budget cannot bridge that gap.

## Round 8 Summary (Branch L — Signal Estimators Deeper)

Deepened signal estimator sweeps across `drift.js`, `challenger.js`, `drift-phases.js`, `index.js`, and `joint-book.js` (horizons, decays, shrinkage, Student-t `NU`, `FADING`, `OFF_SCALE`, `B_RES_W`, `RAW_HEAD_W`, `ANCHOR_W`, `view.mu`, `WEAK/STRONG`, regime gating) against Round 7 (`7.892`) while keeping the `8/8` changed-file budget vs head full with zero new files touched.

Kept six clean, smooth, both-half positive plateau changes (`S4nosp_ws05_ref70`) across 4 already-changed files, lifting Sharpe cleanly past `8.0`:
- `strategy/drift.js`: `ROBUST_NU` `1.35 -> 2.5` (smooth symmetric inverted-U plateau across `2.0..4.0`: `1.0 -> 7.833`, `1.35 -> 7.892`, `1.7 -> 7.902`, `2.0 -> 7.924`, **`2.5 -> 7.941 (+0.049, sp=[+0.039/+0.064], 2xB=+0.046)`**, `3.0 -> 7.937`, `3.5 -> 7.924`, `4.0 -> 7.928`, `5.0 -> 7.868`, `8.0 -> 7.837`, `16.0 -> 7.739`).
- `strategy/challenger.js`: `OFF_SCALE` `0.4 -> 0.25` (flat both-half plateau across `0.15..0.30`: `0.0 -> 7.913`, `0.15 -> 7.928`, **`0.25 -> 7.926 (+0.034, sp=[+0.001/+0.070], 2xB=+0.031)`**, `0.30 -> 7.926`, `0.40 -> 7.892`, `0.50 -> 7.892`).
- `strategy/drift-phases.js`:
  - `NU` `16 -> 32` (smooth plateau across `24..48`: standalone `12 -> 7.887`, `16 -> 7.892`, `24 -> 7.892`, `32 -> 7.904`, `64 -> 7.906`; on `S5`: `16 -> 7.968`, `24 -> 7.976`, **`32 -> 7.986`**, `48 -> 7.984`).
  - `FADING` `0.005 -> 0.008` (all-4-fold positive plateau across `0.006..0.009`: standalone `0.002 -> 7.829`, `0.005 -> 7.892`, `0.006 -> 7.901`, `0.007 -> 7.904`, `0.008 -> 7.904`, `0.009 -> 7.902`, `0.012 -> 7.888`; on `S5`: `0.006 -> 7.963`, `0.007 -> 7.974`, **`0.008 -> 7.986`**, `0.009 -> 7.983`).
  - `WEAK / STRONG` `0.65 / 1.35 -> 0.5 / 1.5` (smooth inverted-U across regime contrast: `1.0/1.0 -> 7.835`, `0.85/1.15 -> 7.867`, `0.75/1.25 -> 7.879`, `0.65/1.35 -> 7.892`, **`0.5/1.5 -> 7.908 (+0.016, sp=[+0.025/+0.006], 2xB=+0.012)`**, `0.4/1.6 -> 7.916`, `0.3/1.7 -> 7.914`, `0.2/1.8 -> 7.895`, `0.1/1.9 -> 7.880`).
- `strategy/joint-book.js`: `REFERENCE` `80 -> 70` (smooth plateau across `65..75` cutting turnover and boosting `2x` cost while preserving a comfortable gross buffer at `0.525`: on `S5`: `80 -> 7.986`, `75 -> 7.984`, `70 -> 7.993 (2xB=+0.107, g=0.522)`, `65 -> 7.998 (g=0.514)`).

Rejected / unchanged after Round 8 sweeps:
- `challenger.js` `SP_TILT = 2.5`: small standalone (`+0.011`), flat/slightly negative on top of the final stack (`8.010` without vs `8.009` with); kept `5.0` for parsimony.
- `challenger.js` `tUse = fastT`: `+0.031` alone (`7.923`), but widened SE and dropped `t0` on top of `S5` (`7.986, SE 0.040, t0=+2.38 -> 7.987, SE 0.048, t0=+1.97`).
- `drift.js`: `DRIFT_DECAY` (`96..336`), `SP_TILT`, `SHADOW_DECAY`, `CONF_MAX`, `ALPHA_VS`, `driftConfidence` base/slope (`const 1` drops `-0.149`), and removing `vr` from `vLag` (`-0.157`).
- `challenger.js`: `B_RES_W`, `tanh` term, `CORR240_W`, `FSTAT_MOD`, `BAND_BASE`, `BAND_NEG_GUARD`, `ANC_LAMBDA`, `CHAL_GAMMA`.
- `drift-phases.js`: `NO_DRIFT`, `IN_STRESS`, `LASTING`, `MARKET_INFORMATION`, and modifying the extra `sqrt(keep)` shrinkage factor on `score` (removing it drops `-0.142`, tightening it hurts `-0.039`).
- `index.js`: `ANCHOR_W = 0.55`, `OUTER_HEAD_W = 0.3`, `RAW_HEAD_W = 1.0`, `ANCHOR_GAMMA = 12.2`, `PRIM_GAMMA = 11.6`, `QP_MS = 24h` (`12h` drops `-0.163`).
- `joint-book.js`: `view.mu` scaling (`0.5`), `pair.weight`, and `pair.move` all well-centered.

### Official Backtest (32 public sample paths, `node tools/backtest.mjs --candidate strategy --head ../repo-head/strategy`)

| Metric | Head (`aafda5b`) | Round 7 (`7.892`) | Round 8 / Branch L (Final) |
|---|---|---|---|
| **Sharpe** | `6.700` | `7.892` | **`8.010`** |
| **Delta vs Head** | — | `+1.192` (`SE 0.275`, `t0=+4.34`) | **`+1.309`** (`SE 0.283`, `t0=+4.63`, `rho 0.9294`) |
| **Delta vs Round 7** | — | — | **`+0.117`** (`SE 0.048`, `t0=+2.43`, `rho 0.9985`) |
| **t-stat vs margin `0.335`** | — | `+3.118` | **`+3.446`** |
| **Split-half Δ vs Head (0–15 / 16–31)** | — | `+1.018 / +1.416` | **`+1.136 / +1.538`** |
| **4-fold Δ vs Head (0–7 / 8–15 / 16–23 / 24–31)** | — | `[+0.70, +1.58, +1.93, +0.96]` | **`[+0.83, +1.69, +2.19, +0.95]`** |
| **Split-half Δ vs R7 (0–15 / 16–31)** | — | — | **`+0.118 / +0.122`** |
| **4-fold Δ vs R7** | — | — | **`[+0.13, +0.11, +0.26, -0.01]`** |
| **2x-cost Δ vs Head / vs R7** | — | `+1.487` / — | **`+1.604` / `+0.117`** |
| **Win rate vs Head / vs R7** | — | `26/32` / — | **`28/32` / `20/32`** |
| **Mean gross** (floor `>= 0.50`) | `0.547` | `0.540` | **`0.525`** |
| **Invested share** (floor `>= 0.50`) | `0.994` | `0.994` | **`0.985`** |
| **Turnover** (`ratio` vs Head / vs R7) | `0.00297` | `0.00225` (`0.758x`) | **`0.00222`** (`0.746x` / `0.984x`) |
| **Cost per path** | `0.00638` | `0.00458` | **`0.00450`** |
| **Per-path Sharpe (p10 / med / p90)** | `-4.04 / 5.63 / 14.34` | `+0.20 / 7.10 / 14.78` | **`+0.57 / 7.39 / 14.42`** |
| **Peek `ic_hour` / `ic_day` (vs Head)** | — | `0.0111 / 0.0552` | **`0.0115 / 0.0560`** (pass) |
| **Shrunk gain vs Head** | — | `0.540` | **`0.574`** |
| **Deterministic** | `true` | `true` | **`true`** |

Files changed vs head (`8/8` allowed, all `<= 300` lines and `<= 64 KiB`):
- `strategy/index.js` (`271` lines)
- `strategy/joint-book.js` (`139` lines)
- `strategy/drift.js` (`223` lines)
- `strategy/execution.js` (`128` lines)
- `strategy/challenger.js` (`191` lines)
- `strategy/risk.js` (`165` lines)
- `strategy/drift-phases.js` (`179` lines)
- `docs/changes/gemini-optimisation.md`

### Honest Distance to Sharpe 10 and Sharpe 20

- **Distance to Sharpe 10**: **`-1.990` Sharpe short** (`8.010` vs `10.000`).
- **Distance to Sharpe 20**: **`-11.990` Sharpe short** (`8.010` vs `20.000`). Slow cross-sectional drift dominates alpha with no causal 1h lead-lag; parameter/layer tuning within the 8-file budget cannot bridge that gap.

## Round 7 Summary (Branch I — Branch G Test + Joint-Book Surface & Structural Exploration)

First tested stacking Branch G (`joint-book.js`: `REFERENCE 120 -> 100`; `execution.js`: `dir_bias 0.54e-4 -> 0.58e-4`) against Round 6 (`7.771`):
- `REFERENCE = 100` alone stacked cleanly (`7.806`, `+0.036`, `SE 0.016`, `t=+2.25`, `sp=[+0.027/+0.043]`, `4f=[+0.01,+0.06,+0.07,+0.01]`, `2xB=+0.042`, `to=0.962x`), though `mean_gross` fell to `0.502`.
- `dir_bias = 0.58e-4` did **not** stack cleanly on `7.771` (`7.773`, `+0.003`, `sp=[+0.016/-0.007]`, `2xB=-0.002`, `SE_H 0.275 -> 0.292`). Combined `G_BOTH` (`7.799`) underperformed `REFERENCE = 100` alone across Sharpe, SE, `t`, 4-fold, `2x`, and turnover; kept `dir_bias = 0.54e-4`.

Then explored all 7 already-changed strategy files (keeping the `8/8` file budget vs head full with zero new files touched) and found four clean, monotonic, both-half plateau changes that stack additively (`+0.065 + 0.018 + 0.027 + 0.011 = +0.121` vs actual **`+0.122`**):
- `strategy/joint-book.js`: `HOLD 67 -> 50`, `AVERSION 38 -> 15`, `REFERENCE 120 -> 80` (`7.771 -> 7.836`, **`+0.065`**, `sp=[+0.042/+0.086]`, `2xB=+0.148`, `g=0.529`, `to=1.000x`, `p10: -1.26 -> +0.35`, `SE_H 0.275 -> 0.270`, `tH 2.67 -> 2.96`). Decoupling `HOLD` (stronger cost discipline) and `REFERENCE` (more weight on `drift-phases.js`) from `AVERSION` (lower risk aversion keeps gross comfortably above `0.50`) unlocks the Branch G gain with generous gross headroom.
- `strategy/drift-phases.js`: `NU 8 -> 16` (`+0.018` incremental on `B_50_15_80` -> `7.854`, `sp=[+0.064/+0.102]`, `4f=[+0.03,+0.11,+0.19,+0.02]`, `SE_H 0.268`, `tH=3.05`). Smooth monotonic curve across `NU = 5..50`; chosen conservatively at `16` to retain Student-t tail protection while cutting variance-weighting noise.
- `strategy/execution.js`: `direction` persistence `0.5 * direction[i] -> 0.8 * direction[i]` (`+0.027` incremental -> `7.881`, `sp=[+0.084/+0.135]`, `2xB=+0.189`, `g=0.541`, `tH=3.09`). Smooth inverted-U across `0.0..1.4` peaking at `0.80` (`0.0 -> 7.648`, `0.5 -> 7.771`, `0.65 -> 7.787`, `0.80 -> 7.801`, `0.95 -> 7.748`, `1.10 -> 7.711`).
- `strategy/challenger.js`: `OFF_SCALE 0.65 -> 0.4` (`+0.011` incremental -> **`7.892`**, `sp=[+0.090/+0.151]`, `2xB=+0.202`, `g=0.540`, `tH=3.12`). Smooth both-half positive peak across `0.4..0.5` (`0.4 -> 7.787`, `0.5 -> 7.786`, `0.65 -> 7.771`, `0.8 -> 7.765`).

Rejected / unchanged after Round 7 sweeps:
- `drift-phases.js` `NO_DRIFT = 0.5`: `+0.013` alone (`7.783`), but negative when stacked on `J` (`7.824 -> 7.820`) and cut gross by `-0.010`.
- `drift.js` `SP_TILT = 0.0`: `+0.008` alone, flat (`+0.001`) once `E80` is stacked (`7.881 -> 7.882`); skipped for parsimony.
- `index.js`: `ANCHOR_W = 0.55` and `OUTER_HEAD_W = 0.3` sit squarely at their inverted-U peaks.
- `joint-book.js`: `EVERY`, `STRESS_HOLD`, `STRESS_AVERSION`, `WIND_DOWN`, `GROSS_BONUS`, `view.mu` scaling all well-centered (or degrade `2x` cost / gross floor).
- `execution.js`: `HEAD_ANCHOR`, `REF_CALM`, `REF_STRESS`, `FEE_MULT`, `factorVariance`, `stress_gamma`, `prev * 15` all well-centered.
- `drift.js`: `DRIFT_DECAY`, `ROBUST_NU` both degraded away from `144` / `1.35`.
- `challenger.js`: `ANC_LAMBDA`, `CHAL_GAMMA`, `B_RES_W`, `CORR240_W`, `SP_TILT`, `tanh` term all well-centered or split-half inconsistent.
- `risk.js`: `SYM_DEPTH_BETA`, `MKT_DEPTH_BETA`, `COV_SHRINK`, `DIAG_SHRINK`, `FACTOR_PEN` all near peaks.

### Official Backtest (32 public sample paths, `node tools/backtest.mjs --candidate strategy --head ../repo-head/strategy`)

| Metric | Head (`aafda5b`) | Round 6 (`7.771`) | Round 7 / Branch I (Final) |
|---|---|---|---|
| **Sharpe** | `6.700` | `7.771` | **`7.892`** |
| **Delta vs Head** | — | `+1.070` (`SE 0.275`) | **`+1.192`** (`SE 0.275`, `t0=+4.34`, `rho 0.9303`) |
| **Delta vs Round 6** | — | — | **`+0.122`** (`SE 0.076`, `t0=+1.61`, `rho 0.9948`) |
| **t-stat vs margin `0.335`** | — | `+2.674` | **`+3.118`** |
| **Split-half Δ vs Head (0–15 / 16–31)** | — | — | **`+1.018 / +1.416`** |
| **4-fold Δ vs Head (0–7 / 8–15 / 16–23 / 24–31)** | — | — | **`[+0.70, +1.58, +1.93, +0.96]`** |
| **Split-half Δ vs R6 (0–15 / 16–31)** | — | — | **`+0.090 / +0.151`** |
| **4-fold Δ vs R6** | — | — | **`[-0.03, +0.26, +0.20, +0.10]`** |
| **2x-cost Δ vs Head / vs R6** | — | `+1.285` / — | **`+1.487` / `+0.202`** |
| **Win rate vs Head / vs R6** | — | — | **`26/32` / `19/32`** |
| **Mean gross** (floor `>= 0.50`) | `0.547` | `0.522` | **`0.540`** |
| **Invested share** (floor `>= 0.50`) | `0.994` | `0.998` | **`0.994`** |
| **Turnover** (`ratio` vs Head / vs R6) | `0.00297` | `0.00222` (`0.746x`) | **`0.00225`** (`0.758x` / `1.015x`) |
| **Cost per path** | `0.00638` | `0.00459` | **`0.00458`** |
| **Per-path Sharpe (p10 / med / p90)** | `-4.04 / 5.63 / 14.34` | `-1.26 / 7.11 / 14.54` | **`+0.20 / 7.10 / 14.78`** |
| **Peek `ic_hour` / `ic_day` (vs Head)** | — | `0.0116 / 0.0583` | **`0.0111 / 0.0552`** (pass) |
| **Shrunk gain vs Head** | — | `0.484` | **`0.540`** |
| **Deterministic** | `true` | `true` | **`true`** |

Files changed vs head (`8/8` allowed, all `<= 300` lines and `<= 64 KiB`):
- `strategy/index.js` (`271` lines)
- `strategy/joint-book.js` (`139` lines)
- `strategy/drift.js` (`223` lines)
- `strategy/execution.js` (`128` lines)
- `strategy/challenger.js` (`191` lines)
- `strategy/risk.js` (`165` lines)
- `strategy/drift-phases.js` (`179` lines)
- `docs/changes/gemini-optimisation.md`

### Honest Distance to Sharpe 10 and Sharpe 20

- **Distance to Sharpe 10**: **`-2.108` Sharpe short** (`7.892` vs `10.000`).
- **Distance to Sharpe 20**: **`-12.108` Sharpe short** (`7.892` vs `20.000`). Slow cross-sectional drift dominates alpha with no causal 1h lead-lag; parameter/layer tuning within the 8-file budget cannot bridge that gap.

## Round 6 Summary (Lane H — Structural Audit Within Changed Files)

Audited all seven already-changed strategy files (`index.js`, `joint-book.js`, `drift.js`, `execution.js`, `challenger.js`, `risk.js`, `drift-phases.js`) against the Round 5 baseline (`7.683`) with zero new files touched (`8/8` file budget vs head preserved). Isolated ESM temp directories per experiment prevented module-cache masking.

Kept three clean, monotonic, both-half positive mechanism changes (`S4`), stacking additively (`+0.048 + 0.025 + 0.013 = +0.086` vs actual `+0.087`):
- `strategy/index.js`: `RAW_HEAD_W` `0.5 -> 1.0` (`+0.048`, `SE 0.030`, `split +0.072/+0.025`, `4f [+0.03,+0.13,+0.02,+0.03]`, `2x +0.048`, `0.984x` turnover). `rawHead` feeds the `HEAD_ANCHOR = 0.2` blend in `execution.js`; using pure `headVec` avoids double-weighting `chalVec` (already 70% of `reference` via `OUTER_HEAD_W = 0.3`).
- `strategy/drift.js`: `DRIFT_DEPTH_BETA` `1.5 -> 0.0` (`+0.025`, `SE 0.033`, `split +0.006/+0.042`, `2x +0.023`, `20/32` wins, `0.998x` turnover). Removes ad-hoc depth downweighting inside `updateDriftAccum` while `risk.js` retains depth-stress covariance scaling (`SYM_DEPTH_BETA = 5.0`).
- `strategy/joint-book.js`: `LONG_RUN` `0.75 -> 1.0` (`+0.013`, `SE 0.020`, `split +0.022/+0.004`, `2x +0.019`, `18/32` wins, `0.995x` turnover). Uses steady-state long-run variance for multi-day horizon forecasts, reducing variance-estimation noise and turnover.

Rejected / unchanged after audit:
- `strategy/drift-phases.js`: `LASTING = 0.25` (`+0.003` alone, `+0.000` on top of `S4` at `7.771`); `IN_STRESS`, `NO_DRIFT` flat.
- `strategy/execution.js`: `HEAD_ANCHOR`, `REF_CALM`, `REF_STRESS`, `GAMMA/SYNC_GAMMA`, `JS_MULT`, `FEE_MULT`, `BAND`, `STEP_DAY`, `horizon`, `direction` persistence (`prev*15 + 0.5*direction`), `stress_gamma`, `stress_fee` all already sit near their both-half peaks. `dir_bias = 0.65e-4` split halves (`-0.013/+0.054`); kept `0.54e-4`.
- `strategy/joint-book.js`: `AVERSION`, `REFERENCE`, `EVERY`, `STRESS_HOLD`, `STRESS_AVERSION`, `view.mu * 0.5` well-centered. Lower `HOLD = 40` and `GROSS_BONUS = 0` improve `2x` cost and `p10`, but push `mean_gross` below the `0.50` floor (`0.459` / `0.463`).
- `strategy/drift.js`: `DRIFT_DECAY = 240` (`-0.067/+0.104`) and `ROBUST_NU = 4.0` (`-0.026/+0.090`) failed split-half consistency; `SP_TILT = 0.0` flat (`+0.000`).
- `strategy/challenger.js`: `B_RES_W`, `ANC_LAMBDA`, `OFF_SCALE`, `CORR240_W`, `BAND_BASE`, `tUse`, `SP_TILT`, `tanh` term already near peaks or split-half inconsistent (`CHAL_GAMMA = 2.0`: `+0.050/-0.012`).
- `strategy/risk.js`: `COV_SHRINK`, `DIAG_SHRINK`, `SYM_DEPTH_BETA`, `MKT_DEPTH_BETA`, `FACTOR_PEN` already near peaks.

### Official Backtest (32 public sample paths, `node tools/backtest.mjs --candidate strategy --head <base-7.683>`)

| Metric | Round 5 Base (`7.683`) | Round 6 / Lane H (`S4`, Final) |
|---|---|---|
| **Sharpe** | `7.683` | **`7.771`** |
| **Delta vs Round 5** | — | **`+0.087`** (`SE 0.053`, `t0=+1.66`, `rho 0.9982`) |
| **Delta vs Head (`6.700`, approx)** | `+0.983` | **`+1.070`** |
| **Split-half Δ vs R5 (0–15 / 16–31)** | — | **`+0.097 / +0.076`** |
| **4-fold Δ vs R5 (0–7 / 8–15 / 16–23 / 24–31)** | — | **`[+0.10, +0.10, +0.04, +0.11]`** |
| **2x-cost Δ vs R5** | — | **`+0.093`** |
| **Win rate vs R5** | — | **`21/32`** |
| **Mean gross** (floor `>= 0.50`) | `0.525` | **`0.522`** |
| **Invested share** (floor `>= 0.50`) | `0.998` | **`0.998`** |
| **Turnover** (`ratio` vs R5) | `0.00227` | **`0.00222`** (`0.977x`) |
| **Cost per path** | `0.00472` | **`0.0046`** |
| **Per-path Sharpe (p10 / med / p90)** | `-1.28 / 7.02 / 14.30` | **`-1.26 / 7.11 / 14.54`** |
| **Peek `ic_hour` / `ic_day` (vs R5)** | — | **`0.008 / 0.042`** (pass) |
| **Shrunk gain vs R5** | — | **`0.083`** |
| **Deterministic** | `true` | **`true`** |

### Round 6 Plateau & Stacking Matrix (vs `7.683`)

- `RAW_HEAD_W` (`index.js`): `0.0 -> 7.638 (-0.045)`, `0.5 -> 7.683`, `0.7 -> 7.705 (+0.022, +0.035/+0.009)`, `0.85 -> 7.703 (+0.020, +0.034/+0.006)`, **`1.0 -> 7.732 (+0.048, +0.072/+0.025, 2x +0.048)`**.
- `DRIFT_DEPTH_BETA` (`drift.js`): **`0.0 -> 7.708 (+0.025, +0.006/+0.042, 2x +0.023)`**, `0.5 -> 7.712 (-0.013/+0.074)`, `1.0 -> 7.691 (-0.012/+0.026)`, `1.5 -> 7.683`, `3.0 -> 7.669 (-0.015)`.
- `LONG_RUN` (`joint-book.js`): `0.50 -> 7.658 (-0.025)`, `0.75 -> 7.683`, `0.85 -> 7.691 (+0.008, +0.007/+0.008)`, `0.95 -> 7.691 (+0.008, +0.010/+0.006)`, **`1.00 -> 7.696 (+0.013, +0.022/+0.004, 2x +0.019)`**.
- Stack: `S2 (RAW+DDB)` `7.748 (+0.065, +0.059/+0.070)` -> `S3 (RAW+LR)` `7.741 (+0.057, +0.082/+0.033)` -> **`S4 (RAW+DDB+LR)` `7.771 (+0.087, SE 0.053, +0.097/+0.076, 4f [+0.10,+0.10,+0.04,+0.11], 2x +0.093, 21/32, 0.977x)`** -> `S5 (S4+LAST=0.25)` `7.771 (+0.087, rejected)`.

### Honest Distance to Sharpe 20

- **Distance to Sharpe 20**: **`-12.229` Sharpe short** (`7.771` vs `20.000`). Slow cross-sectional drift dominates alpha with no causal 1h lead-lag; parameter/layer tuning within the 8-file budget cannot bridge that gap.

## Round 5 Summary (Branch F — Stacking Branch E/D Findings)

Tested Branch E (`execution.js` `factorVariance`, `joint-book.js` `LASTING_LIFT`, `joint-book.js` `RAYDIUM_VAR_MULT`) and Branch D (`posterior.js` remove taper+age decay, `drift-phases.js` `FADING` / `NU`) individually and in combinations on top of Round 4 (`7.333`), with plateau sweeps and a strict `<= 8` files vs head budget:
- `strategy/execution.js`: `factorVariance` `0.7 * gamma * f.mv ** 2 -> 0.05 * gamma * f.mv ** 2` (Branch E; broad plateau across `0.00–0.07` with `0.05` strictly beating `0.0` on Sharpe, SE, `t`, `rho`, wins, and turnover while retaining a soft market-factor hedge)
- `strategy/joint-book.js`: `LASTING_LIFT` `0.75 -> 0.0` (Branch E; monotonic small both-half gain, zero extra files)
- `strategy/drift-phases.js` (**8th file vs head**): `FADING` `0.0005 -> 0.005` (Branch D; smooth plateau across `0.003–0.010`, cuts turnover further while keeping `mean_gross = 0.525` above the `0.50` floor; kept `NU = 8` matching the DGP)

Rejected / not applied from Round 5:
- `strategy/joint-book.js` `RAYDIUM_VAR_MULT = 1.15`: tiny standalone (`+0.011`), negative when stacked with `E1 + E2` (`7.631 -> 7.627`).
- `strategy/posterior.js` remove taper and/or age decay (Branch D1): hurt on `7.333` (`-0.066` both, `-0.097` no-taper, `-0.039` no-age) and when stacked with `E1` (`7.625 -> 7.596`). Also saved the 1 remaining file slot for `drift-phases.js`.
- `strategy/drift-phases.js` `NU = 8 -> 12`: only `+0.002` standalone and `+0.008` stacked; kept `NU = 8` to match the Student-t(8) DGP.

### Official Backtest (32 public sample paths, `node tools/backtest.mjs --head ../repo-head/strategy --json`)

| Metric | Head (`aafda5b`) | Round 4 (`7.333`) | Round 5 / Branch F (Final) |
|---|---|---|---|
| **Sharpe** | `6.700` | `7.333` | **`7.683`** |
| **Delta vs Head** | — | `+0.633` (`SE 0.157`) | **`+0.983`** (`SE 0.258`, `rho 0.9359`) |
| **Delta vs Round 4** | — | — | **`+0.351`** (`SE 0.167`, `t=+2.10` vs 0, `rho 0.9791`) |
| **t-stat vs margin `0.335`** | — | `+1.889` | **`+2.516`** |
| **Split-half Δ vs Head (0–15 / 16–31)** | — | `+0.457 / +0.855` | **`+0.832 / +1.189`** |
| **Split-half Δ vs R4 (0–15 / 16–31)** | — | — | **`+0.375 / +0.334`** |
| **2x-cost Δ vs Head / vs R4** | — | `+0.804` / — | **`+1.192` / `+0.388`** |
| **Win rate vs Head / vs R4** | — | `25/32` / — | **`24/32` / `21/32`** |
| **Mean gross** (floor `>= 0.50`) | `0.547` | `0.538` | **`0.525`** |
| **Invested share** (floor `>= 0.50`) | `0.994` | `0.994` | **`0.998`** |
| **Turnover** (`ratio` vs Head / vs R4) | `0.00297` | `0.00238` (`0.800x`) | **`0.00227`** (`0.764x` / `0.955x`) |
| **Cost per path** | `0.00638` | `0.00500` | **`0.00472`** |
| **Per-path Sharpe (p10 / med / p90)** | `-4.04 / 5.63 / 14.34` | `-2.31 / 6.16 / 14.73` | **`-1.28 / 7.02 / 14.30`** |
| **Peek `ic_hour` / `ic_day`** | — | `0.0090 / 0.0479` | **`0.0107 / 0.0542`** |
| **Shrunk gain vs Head** | — | `0.453` | **`0.477`** |
| **Deterministic** | `true` | `true` | **`true`** |

Files changed vs head (`8/8` allowed, all `<= 300` lines and `<= 64 KiB`):
- `strategy/index.js` (`271` lines)
- `strategy/joint-book.js` (`139` lines)
- `strategy/drift.js` (`223` lines)
- `strategy/execution.js` (`128` lines)
- `strategy/challenger.js` (`191` lines)
- `strategy/risk.js` (`165` lines)
- `strategy/drift-phases.js` (`179` lines)
- `docs/changes/gemini-optimisation.md`

### Round 5 Incremental Stack & Plateau Sweeps

1. **Single changes (vs R4 = `7.333`, Head = `6.700`)**:
   - `E1` (`factorVariance = 0.0`): `7.625` (`dH=+0.925`, `SE=0.274`, `t=+2.15`, `dB=+0.292`, `sB=+0.266/+0.322`, `2xB=+0.326`, `wB=18/32`, `g=0.552`, `to=0.818x`, `p10=-1.18`) — kept (tuned to `0.05` on plateau below).
   - `E2` (`LASTING_LIFT = 0.0`): `7.338` (`dB=+0.005`, `sB=-0.001/+0.012`, `wB=17/32`) — kept (zero new files, monotonic positive with `E1 + D2a`).
   - `E3` (`RAYDIUM_VAR_MULT = 1.15`): `7.343` (`dB=+0.011`, `sB=+0.011/+0.011`), hurt when combined with `E1 + E2` (`7.631 -> 7.627`) — rejected.
   - `D1` (`posterior.js` no taper+age): `7.267` (`dB=-0.066`, `sB=-0.130/+0.006`, `2xB=-0.053`); no taper alone `7.235` (`-0.097`); no age alone `7.294` (`-0.039`) — rejected.
   - `D2` (`drift-phases.js` `FADING=0.005, NU=12`): `7.386` (`dB=+0.054`, `sB=+0.041/+0.071`, `2xB=+0.068`, `wB=22/32`, `to=0.758x`); `FADING=0.005` alone `7.384` (`+0.051`); `NU=12` alone `7.334` (`+0.002`) — kept `FADING=0.005`, kept `NU=8`.
2. **`factorVariance` coefficient plateau (with `LASTING_LIFT=0.0, FADING=0.005`)**:
   - `0.70 -> 7.387 (SE=0.174, t=+2.02, rho=0.9649)`
   - `0.20 -> 7.524 (SE=0.213, t=+2.30, rho=0.9568)`
   - `0.10 -> 7.598 (SE=0.241, t=+2.34, rho=0.9474)`
   - `0.07 -> 7.649 (SE=0.252, t=+2.44, rho=0.9411)`
   - **`0.05 -> 7.683 (SE=0.258, t=+2.52, rho=0.9359, wH=24/32, wB=21/32, g=0.525)`**
   - `0.03 -> 7.677 (SE=0.273, t=+2.35, rho=0.9297)`
   - `0.02 -> 7.698 (SE=0.278, t=+2.39, rho=0.9256)`
   - `0.01 -> 7.669 (SE=0.285, t=+2.22, rho=0.9199)`
   - `0.00 -> 7.677 (SE=0.293, t=+2.19, rho=0.9145)`
3. **`FADING` plateau (on `fv=0.0`)**: `0.0005 -> 7.625`, `0.001 -> 7.638`, `0.002 -> 7.648`, `0.003 -> 7.658`, **`0.005 -> 7.664 (g=0.528)`**, `0.007 -> 7.674 (g=0.522)`, `0.010 -> 7.674 (g=0.515)`, `0.015 -> 7.651 (g=0.507)`.
4. **`LASTING_LIFT` plateau (on `fv=0.0, FADING=0.005`)**: `0.75 -> 7.664`, `0.50 -> 7.667`, `0.25 -> 7.670`, **`0.00 -> 7.677`**.

### Honest Distance to Sharpe 20

- **Distance to Sharpe 20**: **`-12.317` Sharpe short** (`7.683` vs `20.000`). Slow cross-sectional drift dominates alpha with no causal 1h lead-lag; parameter/layer tuning alone cannot bridge that gap.
- **Note on OOS risk**: Lowering `factorVariance` from `0.7` to `0.05` widens `SE` vs head (`0.157 -> 0.258`, `rho 0.96 -> 0.936`) because the execution layer takes larger drift bets relative to the market-factor hedge. On 32 paths both halves gain strongly (`+0.832 / +1.189` vs head, `+0.375 / +0.334` vs R4) and `t` vs `0.335` rises from `+1.889` to **`+2.516`**.

## Round 4 Summary (Historical)

Combined parallel branch findings (Lanes A, B, C) on top of Round 3 (`7.162`), kept only the cleanly stacking both-half plateau changes, and re-verified parameter interactions on the combined base:
- `strategy/risk.js` (**7th file vs head**): `SYM_DEPTH_BETA` `2.5 -> 5.0` (Lane C1; broad smooth plateau across `4.0–10.0`, cuts SE and lifts both halves strongly)
- `strategy/execution.js`:
  - stress gamma `(1 + 1.5 * f.stress)` -> `(1 + 0.5 * f.stress)` (Lane C2; smooth plateau across `0.0–0.5`, trims turnover further)
  - conviction bias `0.50e-4 -> 0.54e-4` (center of the `0.50–0.58` inverted-U plateau on the combined base; both halves positive vs `0.50e-4`, lifts gross buffer and 2x-cost margin)

Rejected / not applied from Round 4:
- **Lane A** (`joint-book.js`: remove `pair.weight * (drift[SOL] - drift[JITOSOL])`; `execution.js` `tilt` was already `0.0` from Round 2): negative on R3 (`-0.004`, `sR = -0.001 / -0.008`, `2xR = -0.005`) and negative on `BC` (`7.320 -> 7.317`).
- **Lane B** (`drift.js`: `SHADOW_DECAY 0.992 -> 0.97`): slightly negative on R3 alone (`-0.004`, `sR = +0.035 / -0.045`, `2xR = -0.023`, `p10 = -3.07`, wins `12/32`). On `C_both`, lower `SHADOW_DECAY` monotonically inflated SE (`0.150 -> 0.179`), dropped `t` vs `0.335` (`+1.78 -> +1.55`), and worsened `p10` (`-2.01 -> -2.54`).

### Official Backtest (32 public sample paths, `node tools/backtest.mjs --head ../repo-head/strategy --json`)

| Metric | Head (`aafda5b`) | Round 1 | Round 2 | Round 3 | Round 4 (Final) |
|---|---|---|---|---|---|
| **Sharpe** | `6.700` | `6.836` | `7.040` | `7.162` | **`7.333`** |
| **Delta vs Head** | — | `+0.136` (`SE 0.090`) | `+0.340` (`SE 0.133`) | `+0.462` (`SE 0.168`) | **`+0.633`** (`SE 0.157`) |
| **Delta vs Round 3** | — | — | — | — | **`+0.171`** (`SE 0.066`, `t=+2.59` vs 0) |
| **t-stat vs margin `0.335`** | — | `-2.21` | `+0.040` | `+0.754` | **`+1.889`** |
| **Split-half Δ vs Head (0–15 / 16–31)** | — | `+0.103 / +0.185` | `+0.213 / +0.497` | `+0.379 / +0.573` | **`+0.457 / +0.855`** |
| **Split-half Δ vs R3 (0–15 / 16–31)** | — | — | — | — | **`+0.077 / +0.282`** |
| **2x-cost Δ vs Head** | — | `+0.212` | `+0.373` | `+0.616` | **`+0.804`** |
| **2x-cost Δ vs Round 3** | — | — | — | — | **`+0.188`** |
| **Win rate vs Head / vs R3** | — | `23/32` / — | `22/32` / — | `23/32` / — | **`25/32` / `21/32`** |
| **Mean gross** (floor `>= 0.50`) | `0.547` | `0.568` | `0.601` | `0.533` | **`0.538`** |
| **Invested share** (floor `>= 0.50`) | `0.994` | `0.996` | `0.997` | `0.994` | **`0.994`** |
| **Turnover** (`ratio` vs Head) | `0.00297` | `0.00290` (`0.977x`) | `0.00301` (`1.014x`) | `0.00242` (`0.814x`) | **`0.00238`** (`0.800x`) |
| **Cost per path** | `0.00638` | — | `0.00643` | `0.00512` | **`0.00500`** |
| **Per-path Sharpe (p10 / med / p90)** | `-4.04 / 5.63 / 14.34` | `-4.23 / 5.77 / 13.48` | `-3.96 / 6.21 / 14.76` | `-2.05 / 6.15 / 14.61` | **`-2.31 / 6.16 / 14.73`** |
| **Peek `ic_hour` / `ic_day`** | — | `-0.00005 / 0.0040` | `0.0064 / 0.0347` | `0.0088 / 0.0478` | **`0.0090 / 0.0479`** |
| **Shrunk gain vs Head** | — | — | `0.265` | `0.318` | **`0.453`** |
| **Deterministic** | `true` | `true` | `true` | `true` | **`true`** |

Files changed vs head (`7/8` allowed, all `<= 300` lines and `<= 64 KiB`):
- `strategy/index.js` (`271` lines)
- `strategy/joint-book.js` (`139` lines)
- `strategy/drift.js` (`223` lines)
- `strategy/execution.js` (`128` lines)
- `strategy/challenger.js` (`191` lines)
- `strategy/risk.js` (`165` lines)
- `docs/changes/gemini-optimisation.md`

### Round 4 Incremental Stack & Plateau Sweeps

1. **A / B / C combination matrix (vs R3 = `7.162`, Head = `6.700`)**:
   - `A` (joint-book pair weight removal): `7.158` (`dR=-0.004`, `sR=-0.001/-0.008`, `2xR=-0.005`, `w=23/15`) — rejected.
   - `B` (`SHADOW_DECAY=0.97`): `7.158` (`dR=-0.004`, `SE=0.182`, `sR=+0.035/-0.045`, `2xR=-0.023`, `p10=-3.07`, `w=24/12`) — rejected.
   - `C1` (`SYM_DEPTH_BETA=5.0`): `7.286` (`dR=+0.124`, `SE=0.151`, `sR=+0.068/+0.186`, `2xH=+0.712`, `w=21/21`, `g=0.520`, `p10=-2.01`) — kept.
   - `C2` (`stress_gamma=0.5`): `7.193` (`dR=+0.031`, `sR=-0.003/+0.075`, `2xH=+0.692`, `to=0.784x`, `w=24/13`) — kept.
   - `C_both` (`C1 + C2`): **`7.302`** (`dH=+0.602`, `SE=0.150`, `t=+1.78`, `dR=+0.140`, `sR=+0.066/+0.227`, `2xH=+0.780`, `w=25/20`, `g=0.526`, `to=0.785x`, `p10=-2.01`).
   - `BC` (`B + C_both`): `7.320` (`SE=0.165`, `t=+1.73`, `p10=-2.49`, `w=24/19`) — rejected due to wider SE, lower `t`, and worse tail.
   - `ABC`: `7.317` (`SE=0.164`, `t=+1.72`, `p10=-2.49`) — rejected.
2. **`SYM_DEPTH_BETA` plateau (with `stress_gamma=0.5`)**: `2.5 -> 7.193`, `3.5 -> 7.270`, `4.0 -> 7.301`, **`5.0 -> 7.302 (SE=0.150, t=+1.78, g=0.526)`**, `6.0 -> 7.293`, `8.0 -> 7.324 (g=0.514)`, `10.0 -> 7.312 (g=0.509)`, `12.0 -> 7.271 (g=0.505)`.
3. **`stress_gamma` plateau (with `SYM_DEPTH_BETA=5.0`)**: `0.0 -> 7.295`, `0.25 -> 7.310`, **`0.5 -> 7.302`**, `0.75 -> 7.285`, `1.0 -> 7.265`, `1.5 -> 7.286`.
4. **`SHADOW_DECAY` plateau (with `C_both`)**: `0.992 -> 7.302 (SE=0.150, t=+1.78)`, `0.985 -> 7.304 (SE=0.160, t=+1.68)`, `0.98 -> 7.291 (SE=0.165, t=+1.55)`, `0.97 -> 7.320 (SE=0.165, t=+1.73)`, `0.96 -> 7.329 (SE=0.173, t=+1.71)`, `0.95 -> 7.312 (SE=0.179, t=+1.55)`. Monotonic SE inflation confirmed rejection.
5. **Interaction sweeps on `C_both` base**:
   - `REFERENCE` (`joint-book.js`): `80 -> 7.294 (g=0.490)`, `100 -> 7.295`, **`120 -> 7.302`**, `150 -> 7.284`, `180 -> 7.281`, `220 -> 7.269`. Kept `120`.
   - `ANCHOR_W` (`index.js`): `0.40 -> 7.218`, `0.45 -> 7.216`, `0.50 -> 7.252`, **`0.55 -> 7.302 (SE=0.150, t=+1.78)`**, `0.60 -> 7.305 (SE=0.162, t=+1.67)`, `0.65 -> 7.312 (SE=0.174, t=+1.59)`. Kept `0.55`.
   - `view.mu` scaling (`joint-book.js`): `0.35 -> 7.307 (g=0.502)`, `0.45 -> 7.305 (g=0.518)`, **`0.50 -> 7.302 (g=0.526, SE=0.150, t=+1.78)`**, `0.55 -> 7.286`, `0.65 -> 7.274`, `0.75 -> 7.265`. Kept `0.50`.
   - `dir_bias` (`execution.js`): `0.35e-4 -> 7.136`, `0.42e-4 -> 7.229`, `0.46e-4 -> 7.264`, `0.50e-4 -> 7.302 (t=+1.78)`, **`0.54e-4 -> 7.333 (t=+1.89, g=0.538, w=25/21)`**, `0.58e-4 -> 7.332 (t=+1.81)`, `0.65e-4 -> 7.301 (t=+1.39)`. Moved to `0.54e-4`.
   - `MKT_DEPTH_BETA` (`risk.js`): flat across `0.0–4.0` (`7.305` to `7.283`); kept `0.5`.
   - `DRIFT_DEPTH_BETA` (`drift.js`): flat across `0.0–4.0` (`7.307` to `7.275`); kept `1.5`.

### Confidence & Honest Distance to Sharpe 10 and Sharpe 20 (Post-Round 4)

- **Confidence of beating acceptance (`delta > 0.335` by `4.25 SE` on 256 fresh 504h hidden-prior paths): Moderate (meaningfully stronger than Round 3).**
  - On the 32 public paths, Round 4 reaches **`+0.633` (`SE = 0.157`, `t = +1.889` vs margin `0.335`)**, with **`+0.804` 2x-cost margin**, **`0.800x` turnover**, **25/32 wins vs head**, **21/32 wins vs R3**, and **both halves strongly positive (`+0.457 / +0.855` vs Head, `+0.077 / +0.282` vs R3)**.
  - Assuming `SE` scales down by `~sqrt(32/256)` (`~0.056`, likely tighter at 504h), `+0.633` is `~5.3 SE` above `0.335` in-sample — clearing the `~0.55+` target rule-of-thumb. Main remaining OOS risk is **in-sample selection across 4 rounds** plus the larger gain on `h2` (`+0.855`) than `h1` (`+0.457`), especially on `dir_bias`. Even without the `dir_bias` nudge (`C_both` at `0.50e-4`), the strategy scores **`7.302` (`+0.602`, `SE = 0.150`, `t = +1.78`, `2xH = +0.780`)**.
- **Distance to Sharpe 10**: **`-2.667` Sharpe short** (`7.333` vs `10.000`).
- **Distance to Sharpe 20**: **`-12.667` Sharpe short** (`7.333` vs `20.000`). Slow cross-sectional drift dominates alpha with no causal 1h lead-lag; parameter/layer tuning alone cannot bridge those gaps.

## Round 3 Summary (Historical)

Stacked two clean, parsimonious, both-half plateau improvements on top of Round 2 (`7.040`):
- `strategy/joint-book.js`: `view.mu` scaling `x + REFERENCE * implied[i]` -> `0.5 * x + REFERENCE * implied[i]` (Bayesian shrinkage on the overconfident `drift-phases.js` forecast relative to the smoothed `reference` book; clears the `0.50` gross floor cleanly at `0.533` with no `GROSS_BONUS` change)
- `strategy/challenger.js`: `B_RES_W` `0.85 -> 0.4` (shifts residual drift weight toward the cleaned equal-weight residual `hMu` and away from the noisier rolling-beta residual `bMu`) and `MKT_DRIFT_GAIN` `0.75 -> 0.0` (removes the noisy market-directional tilt)

### Official Backtest (32 public sample paths, `node tools/backtest.mjs --head ../repo-head/strategy --json`)

| Metric | Head (`aafda5b`) | Round 1 | Round 2 | Round 3 (Final) |
|---|---|---|---|---|
| **Sharpe** | `6.700` | `6.836` | `7.040` | **`7.162`** |
| **Delta vs Head** | — | `+0.136` (`SE 0.090`) | `+0.340` (`SE 0.133`) | **`+0.462`** (`SE 0.168`) |
| **Delta vs Round 2** | — | — | — | **`+0.121`** (`SE 0.059`, `t=+2.05` vs 0) |
| **t-stat vs margin `0.335`** | — | `-2.21` | `+0.040` | **`+0.754`** |
| **Split-half Δ vs Head (0–15 / 16–31)** | — | `+0.103 / +0.185` | `+0.213 / +0.497` | **`+0.379 / +0.573`** |
| **Split-half Δ vs R2 (0–15 / 16–31)** | — | — | — | **`+0.167 / +0.077`** |
| **2x-cost Δ vs Head** | — | `+0.212` | `+0.373` | **`+0.616`** |
| **2x-cost Δ vs Round 2** | — | — | — | **`+0.243`** |
| **Win rate vs Head / vs R2** | — | `23/32` / — | `22/32` / — | **`23/32` / `18/32`** |
| **Mean gross** (floor `>= 0.50`) | `0.547` | `0.568` | `0.601` | **`0.533`** |
| **Invested share** (floor `>= 0.50`) | `0.994` | `0.996` | `0.997` | **`0.994`** |
| **Turnover** (`ratio` vs Head / vs R2) | `0.00297` | `0.00290` (`0.977x`) | `0.00301` (`1.014x`) | **`0.00242`** (`0.814x` / `0.803x`) |
| **Cost per path** | `0.00638` | — | `0.00643` | **`0.00512`** |
| **Per-path Sharpe (p10 / med / p90)** | `-4.04 / 5.63 / 14.34` | `-4.23 / 5.77 / 13.48` | `-3.96 / 6.21 / 14.76` | **`-2.05 / 6.15 / 14.61`** |
| **Peek `ic_hour` / `ic_day`** | — | `-0.00005 / 0.0040` | `0.0064 / 0.0347` | **`0.0088 / 0.0478`** |
| **Shrunk gain vs Head** | — | — | `0.265` | **`0.318`** |
| **Deterministic** | `true` | `true` | `true` | **`true`** |

Files changed vs head (`6/8` allowed, all `<= 300` lines and `<= 64 KiB`):
- `strategy/index.js` (`271` lines)
- `strategy/joint-book.js` (`139` lines)
- `strategy/drift.js` (`223` lines)
- `strategy/execution.js` (`128` lines)
- `strategy/challenger.js` (`191` lines)
- `docs/changes/gemini-optimisation.md`

### Round 3 Systematic Sweeps & Plateau Verification (vs R2 = `7.040`)

1. **`view.mu` scaling (`joint-book.js`)** — *Kept at `0.5` (with `GROSS_BONUS = 4.1e-5`)*:
   - Alone: `0.0 -> 7.019 (g=0.451)`, `0.3 (gb 6e-5) -> 7.093 (p10=-0.59)`, `0.5 -> 7.083 (+0.043, h=+0.052/+0.035, 2xH=+0.534, g=0.528, to=0.810x)`, `0.7 -> 7.065`.
   - On top of `challenger.js` cleanup (`S2`): smooth broad plateau across `0.40–0.60`: `0.40 -> 7.160 (g=0.516)`, `0.45 -> 7.163 (g=0.524)`, **`0.50 -> 7.162 (g=0.533)`**, `0.55 -> 7.152 (g=0.541)`, `0.60 -> 7.144 (g=0.548)`. Chosen at `0.50` for generous gross buffer above `0.50`.
2. **`B_RES_W` (`challenger.js`)** — *Kept at `0.4`*:
   - Smooth inverted-U plateau centered at `0.4`: `0.0 -> 7.066`, `0.2 -> 7.061`, `0.3 -> 7.079`, **`0.4 -> 7.087 (+0.047, h=+0.074/+0.020)`**, `0.5 -> 7.083`, `0.6 -> 7.073`, `0.85 -> 7.040`, `1.0 -> 7.028`.
3. **`MKT_DRIFT_GAIN` (`challenger.js`)** — *Kept at `0.0`*:
   - `0.75 -> 7.040`, `0.0 -> 7.051 (+0.010, SE=0.006, h=+0.013/+0.007)`.
   - Incremental stack on R2: `S1 (vmu*0.5)` = `7.083` (`+0.043`) -> `S2 (+challenger)` = **`7.162` (`+0.121`, `2xH=+0.616`, `p10=-2.05`, `to=0.814x`)**.
4. **Direction conviction bias curve (`execution.js`)** — *Broad plateau confirmed; kept `0.50e-4`*:
   - Smooth inverted-U across `0.48e-4–0.56e-4`: `0.00 -> 6.705`, `0.34 -> 6.936`, `0.40 -> 6.980`, `0.44 -> 7.009`, `0.46 -> 7.021`, `0.48 -> 7.037`, **`0.50 -> 7.040`**, `0.52 -> 7.076`, `0.54 -> 7.069`, `0.56 -> 7.061`, `0.60 -> 7.036`, `0.65 -> 7.029`, `0.70 -> 7.013`.
   - On top of `S2`, raising `0.50e-4 -> 0.52e-4` / `0.54e-4` slightly dropped Sharpe (`7.162 -> 7.135 / 7.136`), so `0.50e-4` was kept.
5. **`REFERENCE` / `ANCHOR_W` joint grid** — *Kept `REFERENCE=120, ANCHOR_W=0.55`*:
   - `REFERENCE`: `80 -> 6.971`, `120 -> 7.040`, `180 -> 7.046`, `260 -> 7.041`, `400 -> 7.020`.
   - `ANCHOR_W`: `0.45 -> 7.027`, `0.55 -> 7.040`, `0.65 -> 7.059`, `0.75 -> 7.027`, `0.85 -> 7.025`, `1.00 -> 6.974`.
   - Stacking `ANCHOR_W=0.65` on top of `S2` reduced Sharpe (`7.065`); reverted.
6. **Rejected / reverted ideas**:
   - `execution.js` `BAND = 4.0`: **spike, not plateau** (`0.0 -> 7.024`, `0.7 -> 7.040`, `1.4 -> 7.040`, `2.5 -> 7.081`, `3.0 -> 7.038`, `4.0 -> 7.155`, `5.0 -> 7.073`, `6.0 -> 6.965`, `8.0 -> 6.898`, `12.0 -> 6.849`, `16.0 -> 6.595`). Kept `BAND = 1.4`.
   - Manual Orca vs Raydium venue tilts (`ex_dir_orca1.2 -> 7.012`, `ex_dir_ray0.8 -> 7.021`, `ex_fee_orca0.5 -> 6.840`, `ex_fee_ray1.5 -> 6.998`): all hurt; exact `costs[i]` model is better.
   - `execution.js` `STEP_DAY = 1.0` (`7.060` alone, hurt when stacked on `S2`: `7.108`), `HEAD_ANCHOR`, `REF_CALM`, `REF_STRESS`, `FEE_MULT`, `GAMMA/SYNC_GAMMA` (split halves disagreed vs R2), stress-gamma.
   - `posterior.js` no age decay (`7.050` alone, `7.138` on `S2`) and no taper (`7.065` alone, `7.113` on `S2`); `spreadPull` tilt `0.08` (`6.993`).
   - `drift-phases.js` `FADING = 0.001` (`7.053` alone, only `+0.006` on `S2` at `7.168` for an extra file); skipped for parsimony and wider gross buffer.
   - `joint-book.js` `EVERY` (`6 -> 6.998`, `24 -> 6.943`), `LONG_RUN` (`0.5 -> 7.023`, `1.0 -> 7.021`), `HOLD` (`45 -> 7.049`, `100 -> 6.986`).

### Confidence & Honest Distance to Sharpe 10 (Post-Round 3)

- **Confidence of beating acceptance (`delta > 0.335` by `4.25 SE` on 256 fresh 504h hidden-prior paths): Moderate-low (meaningfully improved from Low in Round 2).**
  - On the 32 public paths, Round 3 reaches **`+0.462` (`SE = 0.168`, `t = +0.754` vs margin `0.335`)**, with **`+0.616` 2x-cost margin**, **`0.814x` turnover**, **both halves strongly positive (`+0.379 / +0.573` vs Head, `+0.167 / +0.077` vs R2)**, and **p10 improved by `+1.99` Sharpe (`-4.04 -> -2.05`)**.
  - However, beating `0.335` by `4.25 SE` on 256 fresh 504h paths likely needs a true delta around **`~0.50–0.55`**, assuming `SE` scales down by `~sqrt(32/256)` (`~0.059`, possibly tighter at 504h). At `+0.462`, we are close but still modestly short of a high-confidence pass — and the `SE` widened slightly (`0.133 -> 0.168`) because `view.mu * 0.5` changes the book profile relative to head (`rho` moved `0.9856 -> 0.9745`).
- **Distance to Sharpe 10**: **`-2.838` Sharpe short** (`7.162` vs `10.000`). Slow cross-sectional drift dominates alpha with no causal 1h lead-lag; parameter/layer tuning alone cannot bridge the remaining `-2.84` gap.

## Round 2 Summary (Historical)

Stacked principled, both-half structural cleanups on top of Round 1 (`strategy/joint-book.js`: `REFERENCE` `55 -> 120`; `strategy/index.js`: `ANCHOR_W` `0.35 -> 0.55`):
- `strategy/index.js`: `ANCHOR_MOM` `0.2 -> 0.0`, `PRIM_MOM` `0.06 -> 0.0` (removed unadjusted raw log-return momentum books from the Layer 1 blend)
- `strategy/drift.js`: `BETA_MIX` `0.55 -> 0.0` (equal-weight market residual instead of noisy rolling beta in `updateDriftAccum`), `NU_COEF` `0.04 -> 0.0` (removed redundant `tanh` distortion in `driftAlpha`)
- `strategy/execution.js`: removed redundant third JITOSOL/SOL drift-difference tilt (`tilt = 0.0`), and recalibrated the existing sign-persistence conviction bias `0.34e-4 -> 0.50e-4`

### Official Backtest (32 public sample paths, `node tools/backtest.mjs --head ../repo-head/strategy --json`)

| Metric | Head (`aafda5b`) | Round 1 | Round 2 (Final) |
|---|---|---|---|
| **Sharpe** | `6.700` | `6.836` | **`7.040`** |
| **Delta vs Head** | — | `+0.136` (`SE 0.090`) | **`+0.340`** (`SE 0.133`) |
| **Delta vs Round 1** | — | — | **`+0.205`** (`SE 0.094`) |
| **t-stat vs margin `0.335`** | — | `-2.21` | **`+0.040`** |
| **Split-half Δ vs Head (0–15 / 16–31)** | — | `+0.103 / +0.185` | **`+0.213 / +0.497`** |
| **Split-half Δ vs R1 (0–15 / 16–31)** | — | — | **`+0.110 / +0.311`** |
| **2x-cost Δ vs Head** | — | `+0.212` | **`+0.373`** |
| **Win rate vs Head / vs R1** | — | `23/32` / — | **`22/32` / `20/32`** |
| **Mean gross** (floor `>= 0.50`) | `0.547` | `0.568` | **`0.601`** |
| **Invested share** (floor `>= 0.50`) | `0.994` | `0.996` | **`0.997`** |
| **Turnover** (`ratio` vs Head) | `0.00297` | `0.00290` (`0.977x`) | **`0.00301`** (`1.014x`) |
| **Per-path Sharpe (p10 / med / p90)** | `-4.04 / 5.63 / 14.34` | `-4.23 / 5.77 / 13.48` | **`-3.96 / 6.21 / 14.76`** |
| **Peek `ic_hour` / `ic_day`** | — | `-0.00005 / 0.0040` | **`0.0064 / 0.0347`** |
| **Deterministic** | `true` | `true` | **`true`** |

Files changed vs head (`5/8` allowed, all `<= 300` lines and `<= 64 KiB`):
- `strategy/index.js` (`271` lines)
- `strategy/joint-book.js` (`139` lines)
- `strategy/drift.js` (`223` lines)
- `strategy/execution.js` (`128` lines)
- `docs/changes/gemini-optimisation.md`

## Round 2 Diagnosis

### 1. Synthetic market structure (32 public samples, split-half 0–15 vs 16–31)
- **95% of strategy alpha is cross-sectional drift**: Gross PnL decomposition shows `1.473 bps/h` cross-sectional vs `0.056 bps/h` directional (head) and `1.564 bps/h` vs `0.074 bps/h` (R1). Gross Sharpe `7.671` (head) -> `7.730` (R1); cost drag `0.971` -> `0.895` Sharpe.
- **No causal short-horizon lead-lag**: `corr(r_oc[k], r_oo[k+1])` is essentially zero across all lags (`lag 0: -0.0079, t=-0.76`; own: `-0.0057`; cross-symbol: `-0.0045`). An apparent `+0.041` lag-1 cross-symbol `r_oo` correlation and `+0.214` `r_co[SOL,k] -> mkt_oc[k+1]` come solely from the shared bar open `o[k+1]` (non-causal at bar `k` close; `var_co / var_oo ≈ 0.080 ≈ 1/12` on every symbol, consistent with 5-minute sub-steps).
- **Strong volatility clustering**: Range autocorrelation `lag 1h: 0.275` (`0.259/0.290`), `6h: 0.197` (`0.178/0.217`), `24h: 0.121` (`0.110/0.132`); `corr(logD[k], |r_oo[k]|) = -0.0855` (`-0.0795/-0.0916`).
- **Path-drift factor structure**: High cross-path drift correlation across SOL-ecosystem tokens (e.g., `JITOSOL-SOL: 0.885`, `FARTCOIN-SOL: 0.829`), weaker with `CBBTC` (`0.134`).

### 2. Layer ablation & structural audit (vs R1 = `6.836`, Head = `6.700`)
- Layer 1 baseline alone (`headVec`): `5.989` (`-0.711` vs head).
- Layer 1 blended (`reference`): `6.215` (`-0.485`).
- Layer 2 (`posterior` + `execution`, no `joint-book`): `6.732` (`+0.032` vs head, `-0.104` vs R1, `h1=-0.034 / h2=-0.163`).
- `ANCHOR_W = 0.0` (`drift.js` / `prim` only): `6.556` (`-0.280` vs R1, `h1=-0.283 / h2=-0.280`) — proving `drift.js` was systematically weaker than `anchor.js` in both halves.
- `execution.js` conviction bias (`0.34e-4 * direction[i]`): removing it drops Sharpe to `6.573` (`-0.263`, `h1=-0.145 / h2=-0.416`, `gross=0.496`). It follows a smooth inverted-U (`0 -> 6.573`, `0.34e-4 -> 6.836`, `0.45e-4 -> 7.005`, `0.50e-4 -> 7.040`, `0.70e-4 -> 6.889`, `1.0e-4 -> 6.781`).
- `posterior.js` `spreadPull`: genuinely valuable (`-0.098`, `h1=-0.032 / h2=-0.173` when removed).
- `joint-book.js` `pair.move`: genuinely valuable (`-0.044`, `h1=-0.033 / h2=-0.053` when removed).
- **Why each kept cleanup works (incremental stack)**:
  1. `ANCHOR_MOM = 0, PRIM_MOM = 0`: `6.836 -> 6.872` (`+0.036`, `h1=+0.06 / h2=+0.02`, `d2xH=+0.242`). Raw demeaned log returns lack vol scaling, jump clipping, and depth-stress downweighting.
  2. `drift.js`: `BETA_MIX = 0, NU_COEF = 0`: `6.872 -> 6.929` (`+0.057`, `h1=+0.07 / h2=+0.11` vs R1, `d2xH=+0.286`, `to=0.00283`). Matches `anchor.js`'s cleaner equal-weight residual and removes the redundant `tanh` inflation.
  3. `execution.js`: remove duplicate `f.pair` tilt: `6.929 -> 6.936` (`+0.007`, `h1=+0.07 / h2=+0.13` vs R1, `d2xH=+0.294`, `to=0.00282`). Avoids triple-counting JITOSOL/SOL pair mean reversion on top of `posterior.js` `spreadPull` and `pair.js`.
  4. `execution.js`: `direction` conviction bias `0.34e-4 -> 0.50e-4`: `6.936 -> 7.040` (`+0.104`, `h1=+0.11 / h2=+0.31` vs R1, `d2xH=+0.373`).

### 3. Rejected changes
- `posterior.js` `disc = 1 - 0.8*regime` + `execution.js` `REF_STRESS = 0.2` (`S4`): slightly lowered `d2xH` (`+0.294 -> +0.286`) and hurt when combined with `dir_bias=0.50e-4` (`7.040 -> 7.023`); reverted.
- `drift-phases.js`: removing the double `sqrt(keep)` factor on `score[i]` hurt both halves (`-0.028`, `SE=0.013`, `h1=-0.021 / h2=-0.037`) because the extra factor acts as shrinkage on `drift-phases.js`; kept unchanged.
- `anchor.js` `NU = 8.0` (matching Student-t df=8 DGP): hurt severely (`-0.120`, `h1=-0.045 / h2=-0.192`) due to heavy-tailed jumps beyond Student-t(8).
- `joint-book.js`: `view.mu * 0.5` boosted `d2xH` to `+0.349` and cut turnover to `0.00232`, but dropped `mean_gross` to `0.497` (below the `0.50` floor). `REFERENCE = 120` beat both `55` (`6.869`) and `200` (`6.924`) on top of the cleaned stack.

## Confidence & Honest Distance to Sharpe 10

- **Confidence of beating acceptance (`delta > 0.335` by `4.25 SE` on 256 fresh 504h hidden-prior paths): Low.**
  - On the 32 public paths, our final strategy reaches **`+0.340` (`SE = 0.133`, `t = +0.040` vs margin `0.335`)**, with strong split-half consistency (`+0.213 / +0.497`), strong double-cost margin (`+0.373`), and improved p10/median/p90 (`-3.96 / 6.21 / 14.76`).
  - Even if the true fresh-path delta holds at `~+0.340` and SE shrinks by `sqrt(32/256)` to `~0.047` (plus further shrinkage from 504h vs 336h), beating `0.335` by `4.25 SE` requires a true delta of **at least `~0.50–0.55`**, not `0.340`.
  - Additionally, the `direction` bias calibration (`0.34e-4 -> 0.50e-4`) carries out-of-sample risk because `h2` (`+0.311` vs R1) moved more than `h1` (`+0.110` vs R1). Without it (`S3`), the pure structural cleanup alone still scores **`6.936` (`+0.236` vs head, `d2xH = +0.294`, `to = 0.00282`)**.
- **Distance to Sharpe 10**: **`-2.960` Sharpe short** (`7.040` vs `10.000`). With `~95%` of alpha coming from slow cross-sectional drift, zero causal 1h lead-lag, and a strong existing Bayesian stack (`posterior.js` + `drift-phases.js` + `volatility.js` + `pair.js`) already near the information limit of 168h–504h Student-t bars, reaching Sharpe 10 causally on these paths is not achievable with parameter/layer tuning alone.

## Round 1 Summary (Historical)

- `strategy/joint-book.js`: `REFERENCE` `55` -> `120`
- `strategy/index.js`: `ANCHOR_W` `0.35` -> `0.55`
- Result: `6.700` -> `6.836` (`+0.136`, `SE = 0.090`, `23/32` wins, `d2x = +0.212`, `gross = 0.568`, `inv = 0.996`, `to = 0.00290`).

## Gemini five-change round (2026-12-19 GMT+8)

Five proposed fixes ablated individually vs 8.1049 (split-half, 4-fold, 2x-cost, floors):
index Ito anchor correction, drift robust mktRet, drift filled-bar guard,
drift-phases Huber score, and execution dt-scaled direction all tested negative;
all-five stack 8.0104. Two kept: symmetric JITOSOL/SOL spread tilt in drift.js
(8.1102 alone) and mktStress-scaled factor penalty in risk.js (8.1080 alone).
Kept stack: Sharpe 8.1164, h1 8.8708 / h2 7.3226, gross 0.5478, invested 0.9909,
2x-cost 7.3969, deterministic. Full record: docs/changes/gemini5-validation.md.
# Gemini four-change proposal — local ablation validation (2026-12-19 GMT+8)

Baseline (branch-gem5 keep2): Sharpe 8.1164, h1 8.8708 / h2 7.3226,
folds 10.453/6.953/7.538/7.120, gross 0.5478, invested 0.9909,
2x-cost 7.3969, p10 0.968, deterministic.
Each change ablated alone (split-half, 4-fold, 2x-cost, floors):

- execution.js V^-1-weighted factor projection: 7.7065 (-0.4098),
  h1 8.3016 / h2 7.0818 both down, 2x 6.9797, p10 0.052. Rejected.
  The claimed +0.015..+0.040 did not materialise; sign is opposite and large.
- joint-book.js ownVar-based shared covariance (FILL_NOISE removed):
  8.1220 (+0.0056), h1 +0.0079 / h2 +0.0036, 2x 7.4016 (+0.0046),
  gross 0.5468, folds 2/4 above baseline. Kept.
- challenger.js scaleL2-scaled lateEntered l2En (+ l2Ex cap):
  8.1222 (+0.0058), h1 +0.0075 / h2 +0.0044, 2x 7.4039 (+0.0069),
  gross 0.5478, folds 3/4 above baseline. Kept.
- index.js gross-normalised holder.curBook: 8.1156 (-0.0008),
  h1 down, h2 unchanged, 2x down. Rejected (no gain).
- All four stacked as proposed: 7.7225 (-0.3939). Rejected;
  the claimed +0.025..+0.070 (8.14-8.19) did not materialise.

Kept stack (joint-book ownVar shared + challenger scaleL2, both inside the
already-changed 7 strategy files vs head, so still 7/8 changed-file budget;
challenger.js 192 lines, joint-book.js 140 lines):
Sharpe 8.1299 (+0.0135 vs 8.1164), h1 8.8899 (+0.0191) / h2 7.3307 (+0.0080),
folds 10.493/6.941/7.566/7.109 (2 of 4 above baseline), gross 0.5469,
invested 0.9909, floors pass, 2x-cost 7.4080 (+0.0110), turnover 0.002358,
p10 0.968, deterministic. Verified with official tools/backtest.mjs --json.
