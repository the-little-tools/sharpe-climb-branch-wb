# WorkBuddy structural suggestions — local validation (2026-12-19 GMT+8)

Baseline branch-t: Sharpe 8.1023, h1 8.8558 / h2 7.3106, gross 0.5485, 2x-cost Sharpe 7.3850.
Each item ablated alone (split-half, 4-fold, 2x-cost, gross floor, plateau sweep):

- #1 Bayesian cross-path sizing (pDrift from driftAhead, GROSS_BONUS=0, size=a+b*pDrift, 11 variants): all negative, best 8.0839; GROSS_BONUS=0 alone gross 0.4498 below floor. Rejected — upstream layers already conviction-size; double shrinkage.
- #2 Stage A impliedReturns calm-covariance fix: 8.0859, turnover up, 2x down. Rejected.
- #2 fitStrength stressed ahead: now=1 -> IN_STRESS (0.2): 8.1049 (+0.0026), both halves positive, plateau monotone across fs 0.4..1.0, 2x 7.3868, gross 0.5484. Kept (theoretical value, no tuning).
- #3 decoupled Ito: identical at theoretical 0.5/0.5; best sweep 8.1100 but h2 negative. Rejected.
- #4 short-lag taper (4 variants) and James-Stein fMult (3 variants): all negative. Rejected.
- #5 solveL1QPExact swap: 7.9681. Rejected.
- #6 stress sync (estimate before joint.observe): identical on samples (8.1023) but perturbed-depth (+-3% o_depth jitter) 7.0516 vs base 7.3181. Rejected.
- Execution direction-bias stress gate: 8.1017 / 8.0900. Rejected.

Kept: only the fitStrength stressed-ahead fix. Best Sharpe 8.1049, distance to 10 = 1.895.
