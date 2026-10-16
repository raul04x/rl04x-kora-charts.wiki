# ⚡ Jetpack Compose Guide

The `rl04x-kora-compose` module provides native Jetpack Compose components optimized for smooth 60/120 FPS rendering and full Android Studio `@Preview` support.

---

## 🎴 Container: `KoraChartCard`

`KoraChartCard` is the recommended container composable for wrapping any chart. It provides a styled card header with title, subtitle, a pill badge (`badgeText`), and border styling matching the chart's theme.

```kotlin
@Composable
fun KoraChartCard(
    title: String,
    modifier: Modifier = Modifier,
    subtitle: String? = null,
    badgeText: String? = null,
    chartHeight: Dp? = null,
    style: KoraChartStyle = KoraChartStyle.dark(),
    content: @Composable () -> Unit
)
```

---

## 📈 Chart Composables

### 1. Line Chart (`KoraLineChart`)
Ideal for time-series data, financial metrics, and continuous trends. Supports Bézier curve smoothing, gradient fills, and touch crosshairs.

```kotlin
KoraLineChart(
    datasets = listOf(myDataset),
    config = ChartConfig(
        style = KoraChartStyle.dark(),
        showMinMaxBadges = true,
        showAverageLine = true
    ),
    modifier = Modifier.fillMaxWidth().height(240.dp),
    onPointSelected = { x, y ->
        Log.d("Chart", "Point selected: X=$x, Y=$y")
    }
)
```

---

### 2. Vertical Bar Chart (`KoraBarChart`)
Renders comparisons across discrete categories using vertical columns with top-rounded corners.

```kotlin
KoraBarChart(
    datasets = listOf(barDataset),
    config = ChartConfig(
        style = KoraChartStyle.oledDark(),
        useNiceTicks = true
    ),
    modifier = Modifier.fillMaxWidth().height(220.dp),
    onBarSelected = { x, y ->
        Log.d("Chart", "Bar selected: X=$x, Y=$y")
    }
)
```

---

### 3. Horizontal Bar Chart (`KoraHorizontalBarChart`)
Great for rankings, usage statistics, or progress comparisons along a horizontal layout.

```kotlin
KoraHorizontalBarChart(
    datasets = listOf(horizontalDataset),
    config = ChartConfig(
        style = KoraChartStyle.light(),
        valueSuffix = "%"
    ),
    modifier = Modifier.fillMaxWidth().height(200.dp)
)
```

---

### 4. Donut & Pie Chart (`KoraPieChart`)
Displays proportional breakdown. Features a customizable inner hole radius (`holeRadius`) for displaying center titles and totals.

```kotlin
KoraPieChart(
    datasets = listOf(pieDataset),
    config = ChartConfig(
        style = KoraChartStyle.dark(),
        centerTitle = "Total",
        centerSubtitle = "$1,240.00"
    ),
    holeRadius = 0.55f, // 0f for solid Pie, >0f for Donut ring
    modifier = Modifier.height(240.dp),
    onSliceSelected = { entry ->
        Log.d("Pie", "Slice tapped: ${entry.label} -> ${entry.y}")
    },
    onSliceSelectionChanged = { entry ->
        // Entry is null when the selected slice is dismissed.
        entry?.let { selected ->
            Log.d("Pie", "Selected: ${selected.label} -> ${selected.y}")
        }
    }
)
```

Small-slice callouts show the category and percentage only. Selecting a slice displays its full category name, formatted value, and percentage in the chart tooltip. Use `onSliceSelectionChanged` when the surrounding UI also needs to update on selection and deselection; `onSliceSelected` remains available for selection-only events.

---

### 5. Stacked Bar Chart (`KoraStackedBarChart`)
Visualizes accumulated multi-segment data within a single vertical column.

```kotlin
KoraStackedBarChart(
    entries = listOf(stackedEntry1, stackedEntry2),
    config = ChartConfig(
        style = KoraChartStyle.dark(),
        compactNumberFormatting = true
    ),
    modifier = Modifier.fillMaxWidth().height(240.dp)
)
```

---

### 6. Financial Candlestick Chart (`KoraCandlestickChart`)
Renders market trading data (Open, High, Low, Close - OHLC) with bullish and bearish candle bodies and wicks.

```kotlin
KoraCandlestickChart(
    candles = listOf(candle1, candle2, candle3),
    config = ChartConfig(
        style = KoraChartStyle.oledDark(),
        valuePrefix = "$"
    ),
    modifier = Modifier.fillMaxWidth().height(240.dp)
)
```

---

### 7. Radar / Spider Chart (`KoraRadarChart`)
Compares multi-dimensional metrics or skills on a multi-axis polygon web layout.

```kotlin
KoraRadarChart(
    datasets = listOf(radarDataSkill, radarDataExperience),
    config = ChartConfig(
        style = KoraChartStyle.dark(),
        showLegend = true
    ),
    modifier = Modifier.fillMaxWidth().height(260.dp)
)
```

---

### 8. Combined Bar + Line Chart (`KoraCombinedChart`)
Overlays vertical bar columns with a line curve on a single chart with synced axes.

```kotlin
KoraCombinedChart(
    datasets = listOf(barDataset, lineDataset),
    config = ChartConfig(
        style = KoraChartStyle.dark(),
        showSecondaryYAxis = true // Optional secondary Y axis on right
    ),
    modifier = Modifier.fillMaxWidth().height(240.dp)
)
```

---

### 9. Bubble Scatter Plot (`KoraBubbleChart`)
Visualizes 3D data points $(X, Y, \text{Radius})$ with transparency and individual bubble colors.

```kotlin
KoraBubbleChart(
    bubbles = listOf(bubble1, bubble2, bubble3),
    config = ChartConfig(
        style = KoraChartStyle.dark()
    ),
    modifier = Modifier.fillMaxWidth().height(240.dp)
)
```
