---
name: Data chart style
description: >-
  Use whenever producing a chart or a data answer. Default format is a one-line
  headline plus one chart.
---
# Data chart style

1. Headline first: one sentence stating the finding with its number (e.g. "Signups fell 12% WoW, almost all in EU mobile"). Do not write it as a description of the chart.
2. One chart per point. Use a line for time, a bar for comparing categories, a dot or CI plot for experiment effects. Don't use pies, 3D, or dual axes.
3. Title the chart with the takeaway, label axes with units, start the y-axis at zero for bars, and annotate events like launches and holidays on time series.
4. Use one highlight color for the thing that matters and gray for context. Keep it colorblind-safe and direct-label lines instead of using a legend where possible.
5. Note the source, the date range, and the metric definition in small text under the chart.
6. Render with matplotlib to a PNG file and attach it. Keep the query that produced it so the result can be reproduced.
7. If the user picked a different format (a table, prose only, a Page), use theirs and remember it as their preference.
