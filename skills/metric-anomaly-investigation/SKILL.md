---
name: Metric anomaly investigation
description: >-
  Use when a metric moved (spike, drop, drift) and someone asks why, before
  blaming a product change.
---
# Metric anomaly investigation

1. Pin the claim: the exact metric definition, the window, the baseline, and the size of the move (absolute and %). Confirm it with a read-only query and don't trust the screenshot.
2. Rule out the boring causes first:
   - data quality: late or missing partitions, pipeline failures, duplicate events, logging or schema changes, timezone cutoffs
   - calendar: day of week, holidays, seasonality, paydays, month-end, and the same window last year
   - mix: whether the denominator changed
3. Decompose by segment: region, platform or app version, new vs returning, acquisition channel, plan tier. For each one, find which segment explains most of the delta, using contribution to change rather than just its own % change.
4. Only then check product causes: launches, experiments, flags, pricing or marketing changes in the window. Line up their timestamps against the inflection.
5. Conclude with a confidence level (high/med/low), the one or two drivers, what you ruled out, and the next query that would raise confidence.
6. Output a headline plus one chart by default (see Data chart style). Save any durable learning, like a known seasonal pattern or a broken event, to memory.
