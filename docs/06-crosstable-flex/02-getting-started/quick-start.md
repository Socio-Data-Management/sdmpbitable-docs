---
sidebar_position: 2
title: Quick Start
---

<span style={{color: '#ffffff', backgroundColor: '#ffffff'}}>Socio Data Management - All rights reserved</span>


# Quick Start

This guide builds a first CrossTable Flex mixing a number, a text and a chart in the same grid.

## Step 1 — Add the visual

*Get more visuals* → **SDM CrossTable Flex** (see [Installation](./installation.md)), then add it to the report canvas.

## Step 2 — Rows and Columns

Drop one or more variables in **Rows** (for example *Country*, then *City*) and, optionally, in **Columns** (for example *Year*). Each additional variable adds a hierarchy level. With nothing in *Columns*, the measures form the columns.

## Step 3 — Values

Drop your measures in **Values**: for example *Revenue* (a number), *Status* (a text measure) and *Trend* (a number you want to see as a chart). Each measure gets its own section in **Format → Measures**.

## Step 4 — Choose how each measure is displayed

In **Format → Measures**, set **Display as** per measure:

| Choice | Result |
|---|---|
| **Automatic** | Image if the measure's category is *Image URL* or its values are image data URIs; text for a text measure; number otherwise |
| **Number** / **Text** / **Image** | Forced display |
| **Bar (horizontal)** / **Column (vertical)** / **Line** | In-cell chart — see [In-cell Charts](../04-reference/in-cell-charts.md) |

Details in [Measures & Display Types](../04-reference/measures.md).

## Step 5 — Placement and totals

- **Format → Layout → Measures placement**: *Measures in columns* or *Measures in rows*.
- **Format → Totals**: enable *Row totals* and/or *Column totals* (off by default) — see [Totals](../04-reference/totals.md).

## Step 6 — Style the table

**Style** (table style, color theme, font, zebra, borders), **Colors** and **Tile mode**: see [Style & Colors](../04-reference/formatting.md). Header logos and per-level header formatting are in [Table Headers](../04-reference/table-headers.md).

:::tip[Numbers look wrong?]
The visual never formats numbers itself: set the **format string** of the measure in the model (Power BI Desktop → Measure tools).
:::

---

## Next Steps

- [Explore Features](./explore-features.md) — every card, in order.
- [Business cases](../03-use-cases/business-cases.md)

<span style={{color: '#ffffff', backgroundColor: '#ffffff'}}>Socio Data Management - All rights reserved</span>
