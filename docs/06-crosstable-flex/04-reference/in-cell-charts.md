---
sidebar_position: 3
title: In-cell Charts
---

<span style={{color: '#ffffff', backgroundColor: '#ffffff'}}>Socio Data Management - All rights reserved</span>


# In-cell Charts Reference

## Overview

Measures displayed as **Bar**, **Column** or **Line** (see [Measures](./measures.md)) are drawn inside their cell. The **In-cell charts** card sets the dimensions, the scale and the axes of all of them.

**Location**: Format pane → **In-cell charts**.

:::info[Not to be confused with Data Bar / Data Line]
[Data Bar](../../03-crosstable-charts/04-reference/data-bar.md) and [Data Line](../../03-crosstable-charts/04-reference/data-line.md) belong to CrossTable InCell Charts and chart the *survey series* of its engine (with significance overlays, Gap Mode…). CrossTable Flex charts **any measure** as returned, with simpler settings.
:::

## Dimensions

| Setting | Default | Description |
|---|---|---|
| **Chart cell height (px)** | 28 | Height of a chart cell |
| **Chart cell min. width (px)** | 110 | Minimum width of a chart cell |
| **Bar thickness (px)** | 14 | `0` = the bar fills the cell |

## Lines

| Setting | Default | Description |
|---|---|---|
| **Line direction** | Across columns | *Across columns*: a line connects the cells of a row; *Down rows*: it connects the cells of a column |
| **Line thickness (px)** | 2 | |
| **Show markers** / **Marker size (px)** | On / 6 | Point markers |

## Scale

| Setting | Default | Description |
|---|---|---|
| **Scale** | Whole table | Range used to size the charts of a measure: *Whole table*, *Per column* or *Per row* |
| **Include totals in scale** | Off | Whether total cells take part in the range |

The zero axis is always included in the range, so positive and negative values share a common baseline.

## Axes

| Setting | Default | Description |
|---|---|---|
| **Show zero axis** | On | Draws the zero axis |
| **Axis color** | #9E9E9E | |
| **Axis style** | Solid | Solid / Dashed / Dotted |
| **Show value axis (columns as series)** | On | Graduated axis under the charts that show their columns as series. Tick labels are kept inside the cell, so the last value never widens the table or triggers a horizontal scrollbar |

## Columns as series

For a measure set to **Columns as series (one chart)**:

| Setting | Default | Description |
|---|---|---|
| **Series legend** | In column header | *In column header*, *Under the axis*, or *None* |
| **Series value labels** | None | *None*, *All series*, or *Lowest and highest only* |

Series colors come from the measure's **Series colors from** field; the tooltip lists one line per series with its color.

See also [Y Constant Line](./y-constant-line.md).

<span style={{color: '#ffffff', backgroundColor: '#ffffff'}}>Socio Data Management - All rights reserved</span>
