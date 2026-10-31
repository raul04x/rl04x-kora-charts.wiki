# 📈 Chart Types Reference & Data Models

This page details the required data structures and models used to feed each of the 9 chart types in Kora Charts.

---

## 📌 Core Data Models

### 1. `Entry` (Standard X, Y Point)
Used across **Line**, **Bar**, **Horizontal Bar**, **Donut/Pie**, and **Combined** charts. Supports multi-line tooltips via `\n` in `label`.

```kotlin
data class Entry(
    val x: Float,
    val y: Float,
    val label: String? = null,
    val color: Int? = null,
    val textColor: Int? = null
)
```

### 2. `Dataset` (Series Container)
Wraps a list of `Entry` objects with series styling attributes (color, line width, Bézier curves, gradient fills).

```kotlin
data class Dataset(
    val entries: List<Entry>,
    val label: String = "",
    val color: Int = "#14B8A6".toColorInt(),
    val lineWidth: Float = 1.5f,
    val pointRadius: Float = 2.5f,
    val showPoints: Boolean = true,
    val fillAlpha: Float = 0.15f,
    val visible: Boolean = true,
    val isCurved: Boolean = true,
    val gradientFill: Boolean = false,
    val gradientStartColor: Int? = null,
    val gradientEndColor: Int? = null,
    val useSecondaryAxis: Boolean = false,
    val colors: List<Int>? = null,
    val labelTextColor: Int? = null
)
```

For pie charts, `colors` supplies per-entry colors and `labelTextColor` overrides the slice label
text color. `visible` can hide a series in charts that honor dataset visibility.
`gradientStartColor` and `gradientEndColor` optionally override the line fill gradient colors.
Set `useSecondaryAxis = true` to plot a supported dataset against the secondary Y axis.

---

## 📊 Code Examples by Chart Type

### 1. Financial Candlestick Chart (`CandlestickEntry`)
Requires a list of `CandlestickEntry` objects specifying Open, High, Low, and Close (OHLC) values.

```kotlin
val candles = listOf(
    CandlestickEntry(x = 1f, open = 150f, high = 175f, low = 145f, close = 168f, label = "Mon"),
    CandlestickEntry(x = 2f, open = 168f, high = 180f, low = 160f, close = 162f, label = "Tue"),
    CandlestickEntry(x = 3f, open = 162f, high = 195f, low = 158f, close = 190f, label = "Wed")
)

KoraCandlestickChart(
    candles = candles,
    config = ChartConfig(style = KoraChartStyle.dark(), valuePrefix = "$")
)
```

---

### 2. Stacked Bar Chart (`StackedBarEntry`)
Each entry contains segment values (`values`), matching segment colors (`colors`), and optional
segment labels (`segmentLabels`).

```kotlin
val segmentLabels = listOf("Direct Sales", "Online Store", "Retail Partners")

val stackedEntries = listOf(
    StackedBarEntry(
        x = 1f,
        values = listOf(400f, 300f, 200f),
        colors = listOf("#10B981".toColorInt(), "#F59E0B".toColorInt(), "#EF4444".toColorInt()),
        label = "Q1",
        segmentLabels = segmentLabels
    ),
    StackedBarEntry(
        x = 2f,
        values = listOf(500f, 250f, 350f),
        colors = listOf("#10B981".toColorInt(), "#F59E0B".toColorInt(), "#EF4444".toColorInt()),
        label = "Q2",
        segmentLabels = segmentLabels
    )
)

KoraStackedBarChart(
    entries = stackedEntries,
    config = ChartConfig(style = KoraChartStyle.dark(), showLegend = true)
)
```

---

### 3. Radar / Spider Chart (`RadarDataSet`)
Each `RadarDataSet` represents a comparative profile or category evaluated across multi-axis skill dimensions.

```kotlin
val backendSkills = RadarDataSet(
    label = "Backend Dev",
    values = listOf(90f, 75f, 60f, 85f, 95f), // Kotlin, DB, UI, Testing, DevOps
    color = "#38BDF8".toColorInt()
)

val frontendSkills = RadarDataSet(
    label = "Frontend Dev",
    values = listOf(60f, 50f, 95f, 80f, 40f),
    color = "#F43F5E".toColorInt()
)

KoraRadarChart(
    datasets = listOf(backendSkills, frontendSkills),
    config = ChartConfig(style = KoraChartStyle.dark())
)
```

---

### 4. Bubble Scatter Plot (`BubbleEntry`)
Each entry specifies $(X, Y)$ coordinates, bubble radius in DP (`radiusDp`), and custom color.

```kotlin
val bubbles = listOf(
    BubbleEntry(x = 10f, y = 80f, radiusDp = 18f, color = "#14B8A6".toColorInt(), label = "App A"),
    BubbleEntry(x = 25f, y = 45f, radiusDp = 28f, color = "#818CF8".toColorInt(), label = "App B"),
    BubbleEntry(x = 40f, y = 110f, radiusDp = 12f, color = "#F59E0B".toColorInt(), label = "App C")
)

KoraBubbleChart(
    bubbles = bubbles,
    config = ChartConfig(style = KoraChartStyle.dark())
)
```

---

### 5. Donut/Pie Callouts and Selection Tooltip
Pie and donut charts show the category and percentage in compact callouts for small slices; the category is shortened with an ellipsis as needed to keep the percentage visible. Tap a slice to display its full category name, formatted value, and percentage in the tooltip. Touch detection uses the same layout as rendering, including legend space, chart margins, the donut hole, and the selected-slice offset. Automatically calculates relative luminance (**Google WCAG 2.1**) for contrast.

```kotlin
val pieDataset = Dataset(
    entries = listOf(
        Entry(1f, 45f, "Chrome", color = "#F59E0B".toColorInt()),
        Entry(2f, 22f, "Safari", color = "#3B82F6".toColorInt()),
        Entry(3f, 12f, "Firefox", color = "#8B5CF6".toColorInt())
    )
)

KoraPieChart(
    datasets = listOf(pieDataset),
    holeRadius = 0.55f // Donut chart ring
)
```
