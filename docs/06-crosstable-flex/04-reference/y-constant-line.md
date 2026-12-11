---
sidebar_position: 7
title: Y Constant Line
---

<span style={{color: '#ffffff', backgroundColor: '#ffffff'}}>Socio Data Management - All rights reserved</span>


# Y Constant Line Reference

## Overview

A **Y constant line** is a reference line (a target, a threshold, an average) drawn across in-cell charts.

**Location**: Format pane → **Y constant line**.

| Setting | Default | Description |
|---|---|---|
| **Constant line** | Off | Enables the line |
| **Value** | 0 | Fixed value of the line |
| **Value from measure** | *(Value above)* | Takes the value from a measure of the *Values* well (usually hidden); its total, or first value, is used |
| **Charts** | All charts | Applies to all charts or to a single chart measure |
| **Color** / **Transparency (%)** | #F2B705 / 0 | |
| **Line style** / **Width (px)** | Dashed / 2 | Solid / Dashed / Dotted |
| **Position** | In front | *In front* of or *Behind* the bars |
| **Data label** | On | Shows the value next to the line |
| **Label name** / **Label color** | *(empty)* / #605E5C | The label reads `Name = 69` |

:::tip
To make a target dynamic, create a DAX measure for the target, hide it in [Measures](./measures.md) and select it in *Value from measure*.
:::

See also [In-cell Charts](./in-cell-charts.md) for the scale: the line value is part of the chart range.

<span style={{color: '#ffffff', backgroundColor: '#ffffff'}}>Socio Data Management - All rights reserved</span>
