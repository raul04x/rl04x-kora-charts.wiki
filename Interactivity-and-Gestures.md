# 👆 Gestures & Interactivity

Kora Charts is built to deliver a smooth, responsive touch interaction experience on both smartphones and tablets.

---

## 🔍 1. Continuous Touch Scrubbing & Tap-to-Toggle Dismiss

When a user interacts with a chart canvas:
1. **Tap to Select:** Tapping any bar, point, or sector selects the item, draws crosshairs, and displays the floating tooltip badge.
2. **Tap-to-Toggle Dismiss:** Tapping the active selected entry a second time (or tapping outside) immediately closes the tooltip and deselects the item.
3. **Multi-Line `\n` Tooltip Support:** Labels containing newlines `\n` (e.g. `"Toys\nSales: €95k\nTarget: €80k"`) are parsed and rendered as multi-line cards with perfect vertical centering.
4. **Top Canvas Layering:** Tooltip badges are rendered at the absolute front of the Canvas stack, ensuring they are never covered by grid lines or bars.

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

## 🔍 2. 2D Multi-Touch Zoom & Pan

Kora Charts allows users to zoom in and scroll through large datasets smoothly.

### Enabling Zoom in `ChartConfig`:
```kotlin
val config = ChartConfig(
    enableZoom = true,
    zoomScaleX = 1f, // Initial scale
    zoomScaleY = 1f
)
```

* **Pinch-to-Zoom:** Scales the X and Y axes independently using multi-touch pinch gestures.
* **Pan Dragging:** Scrolls through the visible canvas viewport when zoomed beyond `1.0x`.

---

## ♿ 3. TalkBack Accessibility

To ensure visually impaired users can interpret chart data, Kora Charts integrates structured accessibility semantics into Jetpack Compose via the `semantics` API:

```kotlin
// Automatic internal semantics summary generation:
val semanticsSummary = "Line chart with 12 points. Minimum 120, Maximum 1750."
```

When TalkBack is enabled and a chart is focused, the device reads aloud the total data point count and the minimum/maximum value range automatically.
