# 👆 Gestures & Interactivity

Kora Charts is built to deliver a smooth, responsive touch interaction experience on both smartphones and tablets.

---

## 🔍 1. Continuous Touch Scrubbing & Inspection

When a user drags a finger across the chart canvas:
1. Touch coordinates $(X, Y)$ are continuously tracked (`detectDragGestures`).
2. The engine computes the nearest entry point (`engine.nearestEntry`).
3. Crosshair highlight lines with dashed indicator markers are rendered on the canvas.
4. A floating tooltip card displays detailed metrics for the selected entry.
5. The selection callback `onPointSelected` or `onBarSelected` is triggered in real-time.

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
