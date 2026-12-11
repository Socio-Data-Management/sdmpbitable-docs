---
sidebar_position: 1
title: Overview
---

<span style={{color: '#ffffff', backgroundColor: '#ffffff'}}>Socio Data Management - All rights reserved</span>


# CrossTable Flex

**CrossTable Flex** is a multi-measure cross table. Rows and columns come from your model's variables (several levels are possible); each cell shows the **measures** you drop in the *Values* well — as a **number**, a **text**, an **image**, or a small **in-cell chart** (bar, column or line).

Unlike the other SDM table visuals, it **computes nothing**: no percentages, no weighted means, no significance tests. It displays the values exactly as Power BI returns them, and the totals are Power BI's own native subtotals. Use it for dashboards that mix heterogeneous measures (a KPI, a status text, a logo, a trend) in one grid.

---

## Why a separate visual?

The other SDM table visuals — [Xtended Table](../../02-xtendedtable/01-introduction/overview.md), [CrossTable InCell Charts](../../03-crosstable-charts/01-introduction/overview.md) and [CrossTable (Legacy)](../../04-crosstable-legacy/01-introduction/welcome.md) — are built around the **survey-table engine**: percentage and mean series, bases, significance tests, thresholds. They expect measures that follow that convention.

CrossTable Flex does the opposite: **any measure, any kind of content, no convention**. Each measure is displayed on its own terms, and the visual stays out of the calculation.

---

## Feature comparison

| Feature | Xtended Table / InCell Charts | CrossTable Flex |
|---|:---:|:---:|
| Hierarchical rows and columns | ✅ | ✅ |
| Several measures with **different display types** (number, text, image, chart) | ❌ | ✅ |
| In-cell **bar / column / line** per measure | Data Bar / Data Line | ✅ *(see [In-cell Charts](../04-reference/in-cell-charts.md))* |
| "Columns as series" chart (one chart per row, one series per column) | Grouped charts | ✅ |
| Y constant line on charts | ❌ | ✅ |
| Percentage & Mean series, bases | ✅ | ❌ — values shown as returned |
| Significance tests | ✅ | ❌ |
| Ranking, Cell Rules, Thresholds & masking | ✅ *(depending on the visual)* | ❌ |
| Sorting settings card | ✅ | ❌ — use the sort of the Power BI visual |
| Totals / sub-totals | Computed by the visual | Native Power BI subtotals |
| Table Headers editors (⚙) and header logos lookup | ✅ | ✅ *(see [Table Headers](../04-reference/table-headers.md))* |
| Table styles, 9 color themes, Tile mode | ✅ | ✅ *(see [Style & Colors](../04-reference/formatting.md))* |
| Cell tooltip | ✅ *(bases, index, significance…)* | ✅ *(row / column / value only — see [Interactions](../04-reference/interactions.md))* |
| Excel export (Pro) | ✅ | ✅ |

If you need percentages, means or significance, use [Xtended Table](../../02-xtendedtable/01-introduction/overview.md). If you want the survey numbers turned into in-cell bars, use [CrossTable InCell Charts](../../03-crosstable-charts/01-introduction/overview.md). Nothing stops you from placing several of them on the same report page.

---

## Data roles

| Data role | Description |
|---|---|
| **Rows** | Row variables — several levels possible |
| **Columns** | Column variables — several levels possible |
| **Values** | The measures: numbers, texts or images |

There is no *Base*, *Unweighted Base*, *Merge Formula* or *Additional Series* role: the visual does not need them. Header logos use the lookup of the [Table Headers](../04-reference/table-headers.md#header-logos) card.

---

## Formats, images and totals

- **Formats** — numbers, dates and headers use the **format string defined in the model** (measure or column, set in Power BI Desktop) and the report language. The visual has no numeric format setting of its own.
- **Images** — they must be **data URIs** (base64 or inline SVG text), which covers DAX "SVG" measures. External `http` URLs are refused, to comply with Power BI certification rules.
- **Totals** — row and column totals come from Power BI's **native subtotals**, off by default. See [Totals](../04-reference/totals.md).

---

## Where to go next

- [Quick Start](../02-getting-started/quick-start.md) — build your first Flex table.
- [Explore Features](../02-getting-started/explore-features.md) — a walkthrough of every Format-pane card.
- [Measures & Display Types](../04-reference/measures.md) — how each measure is rendered.
- [In-cell Charts](../04-reference/in-cell-charts.md) — bars, columns, lines, scales, axes, legends.
- [Y Constant Line](../04-reference/y-constant-line.md) — a reference line across charts.
- [Table Headers](../04-reference/table-headers.md) — per-level header presentation and logos.
- [Editions Comparison](./editions.md) — Free vs Pro.

:::note[Licensing]
CrossTable Flex is licensed independently from the other table visuals — see [Editions Comparison](./editions.md).
:::

<span style={{color: '#ffffff', backgroundColor: '#ffffff'}}>Socio Data Management - All rights reserved</span>
