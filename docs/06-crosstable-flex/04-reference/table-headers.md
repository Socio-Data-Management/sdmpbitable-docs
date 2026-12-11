---
sidebar_position: 6
title: Table Headers
---

<span style={{color: '#ffffff', backgroundColor: '#ffffff'}}>Socio Data Management - All rights reserved</span>


# Table Headers Reference

## Overview

The **Table headers** card controls how column and row header levels look, and holds the **header logos** lookup. It uses the same schema-driven ⚙ editors as the other SDM tables, with **one block per header level and no ceiling**.

**Location**: Format pane → **Table headers**. Three JSON fields — *Column headers*, *Row headers* and *Header logos* — are edited with the icons shown at the top-right of the visual in **Edit** view: **🏛️** (Column editor), **📝** (Row editor) and **🖼️** (Header logos).

📖 The editors behave like those of [CrossTable InCell Charts → Table Headers](../../03-crosstable-charts/04-reference/table-headers.md) and [Xtended Table → Table Headers](../../02-xtendedtable/04-reference/table-headers.md); this page lists what CrossTable Flex offers.

## Column editor — fields per level

| Field | Description |
|---|---|
| **Show this header** | Hides the level (the other fields then disappear) |
| **Header colors** | *Inherit from table style* or *Custom* (Background, Font color) |
| **Font / Font size / Bold / Italic / Underline** | Typography (font size `0` = table size) |
| **Additional CSS** | Advanced; use `!important` to override the fields above |
| **Logo table**, **Logo placement**, **Logo size (px)** | Logo from a [lookup table](#header-logos); placement *Logo only* / *Logo above text* / *Logo under text* |
| **Min. width (px)** | `0` = auto |
| **Separator before each group** | None / Dotted / Dashed / Axis / Solid / Double, with **color** and **width (px)** |

## Row editor — fields per level

Same *Header* and *Logo* sections, plus **Show this header column** and **Width (px)**.

## Header logos

The **🖼️ Header logos** lookup associates a header text (exact match) with an image — **base64 or `data:image/…` URI** — resolved entirely in the visual, at no query cost. An optional **Logo table** name lets several lookups coexist (e.g. `country`, `brands`); a level picks its table in *Logo table*.

See the [Header Logos tutorial](../../03-crosstable-charts/03-use-cases/tutorial-header-logos.md) and [Logos in Headers](../../02-xtendedtable/04-reference/logos.md) — the lookup works the same way. CrossTable Flex has no *Additional Series* role, so the DAX-measure variant of the tutorial does not apply.

<span style={{color: '#ffffff', backgroundColor: '#ffffff'}}>Socio Data Management - All rights reserved</span>
