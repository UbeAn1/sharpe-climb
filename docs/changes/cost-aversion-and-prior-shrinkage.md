# Price trading costs closer to what they are, and bet less on drift being there

Two small, related robustness changes, nothing else touched.

- **Challenger cost aversion** (`strategy/challenger.js`): `CM_BASE` 0.08 → 0.14 and `BAND_BASE` 0.024 → 0.034.
  The optimizer prices trading at roughly a tenth of the real cost and relies on the deadband to catch the rest;
  on thin pools (25 bps fee plus impact) that underpricing invites trades whose edge does not cover their cost.
  Pricing costs a little closer to reality, with a proportionally wider band, trades slightly less and should
  hold up better when costs double.
- **Drift prior shrinkage** (`strategy/drift-phases.js`): `NO_DRIFT` 0.25 → 0.35. The prior share of paths
  with no drift at all is a guess about the hidden prior; shrinking toward "maybe there is no drift" loses a
  little on strong-drift paths and avoids systematic over-betting on paths where there is nothing to earn.

Evidence on the 32 public samples (in-sample, direction only): head Sharpe 6.70 → 6.77, paired gain +0.065
(SE 0.051, correlation 0.9982), gross 0.547 → 0.528, turnover 0.0030/h → 0.0028/h, and the gain at twice the
trading costs is +0.081. Each half alone is also positive on the samples (cost aversion +0.046, shrinkage
+0.018) and passes the doubled-cost check. The sample gain is well below the desk margin, so this is a
robustness bet on fresh paths, not a claim the samples prove it.
