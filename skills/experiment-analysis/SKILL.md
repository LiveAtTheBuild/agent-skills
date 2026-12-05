---
name: Experiment analysis
description: 'Use for A/B test design, power or sample-size checks, and experiment readouts.'
---
# Experiment analysis

## Design
1. Pick one primary metric and two or three guardrails, decided before any data is seen.
2. Compute power: from the baseline rate or variance, the minimum detectable effect, alpha 0.05, and power 0.8, give the required n per arm and the days needed at current traffic.
3. Settle the unit of randomization and the unit of analysis. If they differ, flag clustering.

## Readout
1. Check sample ratio mismatch with a chi-square test on assignment counts. If p < 0.001, stop and say the result isn't trustworthy.
2. Check exposure balance: pre-period metrics and key covariates by arm.
3. Report the effect with its 95% CI, both absolute and relative, and the p-value. Use CUPED or a pre-period adjustment when a pre-period exists.
4. Check the guardrails, then novelty effects (effect by day since exposure) and segment heterogeneity. Label segment cuts as exploratory and correct for multiple comparisons.
5. Give a verdict of ship, don't ship, or extend, with one sentence of why. Don't call a test early unless it was designed for sequential testing.

Output a headline, a chart of the effect with its CI, and a short table. Save the experiment summary to memory.
