---
sidebar_position: 8
title: Interactions
---

<span style={{color: '#ffffff', backgroundColor: '#ffffff'}}>Socio Data Management - All rights reserved</span>


# Interactions Reference

## Selection (cross-filtering)

With **Cross-filter on click** enabled in [Style](./formatting.md), a click on a data cell or on a header selects the corresponding row/column intersection and cross-filters the other visuals of the page. **Ctrl/Cmd+click** adds to the selection. Total cells are not selectable. A cell that merges all columns (*Columns as series* or *Once per row*) selects the row only.

## Tooltip

Hovering a cell shows a native Power BI tooltip with the **row path**, the **column path** and the **measure value**. For a *Columns as series* chart, it lists one line per series with its color.

:::note[Images are left out]
The native tooltip can only display text. A measure displayed as an **image**, and a header that only has a logo (no text label), are therefore **omitted** from the tooltip rather than shown as a placeholder glyph. Headers and measures that have a text label are always listed. This is simpler than the [Cell Tooltip](../../04-crosstable-legacy/04-reference/tooltip.md) of the survey visuals: there are no bases, indices or significance data here.

## Resizing columns

In the report **Edit** view, a **grip** appears on the right edge of each measure header and of the row-header column. Drag it to set the width: a dashed guide and the width in px follow the mouse, and the value is saved on release. **Double-click** the grip to return to automatic width.

The saved value is the same as the **Min. width (px)** of the measure in [Measures](./measures.md#fields-per-measure), or the **Row header min. width (px)** of the [Layout](./layout.md) card — you can also type it there.

## Context menu (right-click)

| Entry | Effect |
|---|---|
| **Excel export** | Exports the table with its formatting — **Pro edition** (see [Editions](../01-introduction/editions.md)) |
| **Clear selection** | Clears the cross-filter selection |
| **Diagnostic** | Shows diagnostic information (to send to support) |
| **About** | Version, license and documentation link |

Excel export and selection entries appear only where the host allows interactions.

## Empty data

When the dataset is empty, the **Empty data** card controls the message shown instead of the table. Same card as in the other visuals: see [Global Threshold](../../05-common-settings/global-threshold.md).

<span style={{color: '#ffffff', backgroundColor: '#ffffff'}}>Socio Data Management - All rights reserved</span>
