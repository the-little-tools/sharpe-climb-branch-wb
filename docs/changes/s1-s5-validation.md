# Second analysis (S1-S7) — local validation (2026-12-19 GMT+8)

Baseline branch-wb: Sharpe 8.1049, h1 8.8584 / h2 7.3135, gross 0.5484, turnover 0.00236/h,
2x-cost Sharpe 7.3868, deterministic. Each variant ablated alone vs baseline: split-half,
4-fold, 2x-cost, gross floor, plateau sweep, 1000x path bootstrap P(delta>0).
Retention rule: all gates pass, including both halves positive and a plateau neighbourhood.

- S1 conditional risk metric (execution layer): global scale exp(2a*(trend+stress*ln ratio)),
  a in -0.5..1.0, stress-only and trend-only forms, and per-symbol varFast/varSlow,
  gkFast/gkSlow, max(vr,gr) to powers 0.25/0.5/1.0 (18 variants): all negative,
  monotone in strength (best -0.031 stress-only; per-symbol vr^0.25 -0.115, vr^1 -0.447,
  gross falls to 0.485). Reverse direction also negative. Rejected: execution gamma already
  conditions on stress/trend/ratio; adding conditional variance double-counts.
- S3 per-symbol cost-hold: joint-book hold_i = hold*(c_i/geomean)^p and execution
  horizon_i likewise, p in -0.5..1.0; execution BAND and challenger adaptive-band cost
  exponents 0.5..1.5 (24 variants): all negative except two noise-level points
  (execution band q=0.75 +0.0025 folds mixed wins 9/32; challenger band q=1.25 +0.0030
  h2 negative). Peak is at the current uniform hold / linear cost band. Rejected.
- S4 JITOSOL/SOL spread unification (proxies): zeroing/scaling drift.js SP_TILT (1.2) and
  challenger.js SP_TILT (5.0) on a grid, aligning half-lives 24/48/96, single-source forms
  (~20 variants). Reduced total tilt is consistently mildly positive in total
  (best drift x0.25 + challenger x0: +0.0269, boot 0.82) but driven by h1 with h2 <= 0 in
  nearly every neighbour; the one both-half-positive point (drift 0 + challenger 2.5:
  +0.0176, h +0.032/+0.002, folds 3/4, boot 0.83) sits among h2-negative neighbours,
  so it is not a plateau. Rejected under the all-gates rule; a true single-Kalman
  unification was not implemented (multi-file, posterior.js at 300-line cap).
- S5 event-driven re-optimisation: joint-book EVERY 1/3/4/6/24 (all -0.060..-0.103),
  12h grid phase offsets 3/6/9h (-0.148..-0.177), event trigger on reference-book L1 move
  replacing the grid (thresholds 0.02..0.2, all negative), event trigger added on top of
  the 12h grid (identical to baseline: the book only changes on the 12h forecast grid).
  Current aligned 12h grid is the peak. Rejected.
- S2/S6 feasibility only (not implemented): view.mu weight 0.25/0.75/1.0 all sharply
  negative and gross-distorting, confirming alpha-space reweighting needs full gross/
  REFERENCE rebalancing; S6 single-estimator refactor spans 4+ files against the 8-file
  budget (7 already changed) and posterior.js 300-line cap. Neither justified after
  S1/S3/S4/S5 all failed.

Kept: nothing. Best remains branch-wb Sharpe 8.1049, distance to 10 = 1.895.
The second analysis's ceiling judgement (10 unreachable, realistic 8.3-8.6) is not
supported by these ablations either: the low-risk structural space tested here is
already at its local peak, consistent with the first WorkBuddy validation.
