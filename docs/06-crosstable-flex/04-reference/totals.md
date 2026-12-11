---
sidebar_position: 4
title: Totals
---

<span style={{color: '#ffffff', backgroundColor: '#ffffff'}}>Socio Data Management - All rights reserved</span>


# Totals Reference

## Overview

In CrossTable Flex, totals are **never computed by the visual**. They are Power BI's **native subtotals**, requested from the data model, so every measure aggregates according to **its own DAX definition** (a sum, an average, a ratio…). They are **off by default** so the query stays light.

**Location**: Format pane → **Totals**.

| Setting | Default | Description |
|---|---|---|
| **Row totals** | Off | Adds the total of the row groups |
| **Column totals** | Off | Adds the total column |
| **Row totals position** | Bottom | Top or Bottom |
| **Total label** | *(empty = "Total")* | Label of the total |
| **Bold totals** | On | |
| **Totals background** | #F2F2F2 | |

:::note[Different from the survey visuals]
[Totals & Subtotals](../../02-xtendedtable/04-reference/totals.md) in Xtended Table are computed with the visual's own engine (bases, weighting, per-level sample model). None of that applies here; a measure whose total looks wrong must be fixed in its DAX.
:::

:::tip[Total looks wrong?]
A measure that is not additive (a filtered base, a ratio) needs a DAX expression written for the total context. See the [filtered base measure trap](../../02-xtendedtable/04-reference/understanding-bases.md).
:::

<span style={{color: '#ffffff', backgroundColor: '#ffffff'}}>Socio Data Management - All rights reserved</span>
