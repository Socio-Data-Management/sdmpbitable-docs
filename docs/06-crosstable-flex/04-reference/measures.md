---
sidebar_position: 2
title: Measures & Display Types
---

<span style={{color: '#ffffff', backgroundColor: '#ffffff'}}>Socio Data Management - All rights reserved</span>


# Measures & Display Types

## Overview

The **Measures** card has **one section per measure** of the *Values* well. It decides how the measure is rendered in the cells.

**Location**: Format pane → **Measures**.

## Display as

| Value | Rendering |
|---|---|
| **Automatic** | *Image* if the measure's category is *Image URL* or all its values are image data URIs; *Text* for a text measure; *Number* otherwise |
| **Number** | Value formatted with the measure's **model format string** |
| **Text** | The text as returned |
| **Image** | The data URI as an image (height set below) |
| **Bar (horizontal)** | In-cell horizontal bar — see [In-cell Charts](./in-cell-charts.md) |
| **Column (vertical)** | In-cell vertical column |
| **Line** | In-cell line connecting neighbouring cells |

:::info[Images must be data URIs]
Base64 images and inline SVG text (DAX "SVG" measures) are accepted. External `http` URLs are refused, as in the other SDM visuals, for certification reasons.
:::

## Fields (per measure)

| Field | Applies to | Description |
|---|---|---|
| **Display as** | All | See above |
| **Header label** | All | Empty = measure name |
| **Alignment** | All | Cell alignment — Automatic / Left / Center / Right |
| **Header alignment** | All | Automatic = the *Column headers alignment* of the [Layout](./layout.md) card |
| **Min. width (px)** | All | `0` = automatic. Also set by dragging the header grip in Edit view — see [Resizing columns](./interactions.md#resizing-columns) |
| **Columns** | Charts | *One cell per column* (default), *Once per row* (a single cell per row, first non-blank value) or *Columns as series (one chart)* — one chart per row where each column is a series |
| **Series colors from** | Charts, *Columns as series* | A measure returning a `#RRGGBB` color per column (usually hidden). *Automatic palette* if none |
| **Show value** | Charts | Prints the value in the chart cell |
| **Color / Negative color** | Charts | Bar / column / line color, and color of negative values |
| **Image height (px)** | Image | Image height |
| **Hide this measure** | All | Removes the measure from the display (useful for color or constant-line measures) |

:::tip[Number formats]
Format strings come from the model, never from the visual: set them on the measure in Power BI Desktop.
:::

See also [Table Content](../../02-xtendedtable/04-reference/table-content.md) for the survey-oriented equivalent in Xtended Table.

<span style={{color: '#ffffff', backgroundColor: '#ffffff'}}>Socio Data Management - All rights reserved</span>
