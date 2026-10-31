# 👆 Gestures & Interactivity

Kora Charts is built to deliver a smooth, responsive touch interaction experience on both smartphones and tablets.

---

## 🔍 1. Continuous Touch Scrubbing & Tap-to-Toggle Dismiss

When a user interacts with a chart canvas:
1. **Tap to Select:** Tapping any bar, point, or sector selects the item, draws crosshairs, and displays the floating tooltip badge.
2. **Tap-to-Toggle Dismiss:** Tapping the active selected entry a second time (or tapping outside) immediately closes the tooltip and deselects the item.
3. **Left-Aligned Multi-Line `\n` Tooltips:** Labels containing newlines `\n` (e.g. `"Q1\nNorth America: $25k\nEurope: $35k\nTotal: $60k"`) are parsed and rendered left-aligned with equal padding for clean readability.
4. **Stacked Bar Segment Breakdown:** Tapping a Stacked Bar column displays a complete multi-line card detailing every individual segment series label, value, and column sum.
5. **Top Canvas Layering:** Tooltip badges are rendered at the absolute front of the Canvas stack, ensuring they are never covered by grid lines or bars.

### Pie and Donut Slice Details

Small pie/donut slices use compact callouts containing only the category name and percentage; long names are shortened with an ellipsis while preserving the percentage. Selecting a slice displays the full category name, formatted value, and percentage in the tooltip. Both integrations provide a callback for selection changes, including deselection:

Pie slice hit testing uses the same geometry as drawing. Selection respects the chart's padding and legend space, distinguishes the donut hole from the ring, and follows the small offset applied to a selected slice. This keeps taps aligned with the visible slice in both Compose and Android Views.

```kotlin
// Compose
KoraPieChart(
    datasets = pieData,
    onSliceSelectionChanged = { entry -> selectedEntry = entry }
)

// Android Views
pieChartView.onSliceSelectionChangedListener = { entry ->
    selectedEntry = entry // null when the selection is cleared
}
```

### Jetpack Compose Callback Example:
```kotlin
KoraLineChart(
    datasets = listOf(myDataset),
    config = ChartConfig(
        showTooltip = true,
        showHighlightLineX = true,
        showHighlightLineY = true
    ),
    onPointSelected = { x, y ->
        // Receive continuous coordinate updates
        println("Inspecting point: X=$x, Y=$y")
    }
)
```

---

## 🔍 2. Multi-Touch Zoom & Pan

Line, vertical bar, horizontal bar, stacked bar, candlestick, and bubble charts support multi-touch
Zoom & Pan. Set `enableZoom = true` to turn the gestures on; the default is `false`. Pie, radar, and
combined charts do not currently implement these gestures.

### Enabling Zoom in `ChartConfig`:
```kotlin
val config = ChartConfig(
    enableZoom = true,
    zoomScaleX = 1f, // Initial scale
    zoomScaleY = 1f,
    panOffsetX = 0f, // Initial horizontal offset
    panOffsetY = 0f  // Initial vertical offset
)
```

* **Pinch-to-Zoom:** Scales the chart using a multi-touch pinch gesture.
* **Pan Dragging:** Moves through the visible chart area when zoomed beyond `1.0x`.

---

## ♿ 3. TalkBack & Accessibility Support

To ensure visually impaired users can interpret chart data seamlessly across all platforms:

### Jetpack Compose (`rl04x-kora-compose`):
All 9 chart composables (`KoraLineChart`, `KoraBarChart`, `KoraPieChart`, `KoraStackedBarChart`, `KoraHorizontalBarChart`, `KoraCandlestickChart`, `KoraBubbleChart`, `KoraRadarChart`, `KoraCombinedChart`) automatically configure Compose accessibility semantics using `contentDescription` and `role = Role.Image`:

```kotlin
// Generated internal semantics summary:
"Line chart with 12 points. Minimum 120.0, Maximum 1750.0."
```

When TalkBack is enabled and a user focuses on any chart, the screen reader announces the chart type, item count, and data value bounds automatically.

### Android Views (`rl04x-kora-views`):
`KoraBarChartView`, `KoraLineChartView`, and other XML View wrappers automatically update their `contentDescription` property whenever `setData()` or point selection changes, providing equivalent TalkBack screen reader support in traditional View hierarchies.
