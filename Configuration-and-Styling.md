# 🛠️ Configuration & Styling

All visual and functional customization in Kora Charts is driven by two immutable configuration models: **`ChartConfig`** (functional options, tooltips, and data formatting) and **`KoraChartStyle`** (color scheme and theme presets).

---

## ⚙️ 1. `ChartConfig` Model

`ChartConfig` controls interactive elements, formatters, reference lines, target zones, tooltip styling, and axis behavior.

| Property | Type | Default Value | Description |
| :--- | :--- | :--- | :--- |
| `style` | `KoraChartStyle` | `KoraChartStyle.dark()` | Color theme applied to the chart. |
| `showGrid` | `Boolean` | `true` | Shows or hides horizontal grid lines. |
| `showVerticalGrid` | `Boolean` | `false` | Shows or hides vertical grid lines. |
| `showAxes` | `Boolean` | `true` | Shows X and Y axis lines. |
| `showLegend` | `Boolean` | `false` | Shows dataset legend labels. |
| `showTooltip` | `Boolean` | `true` | Displays floating card tooltip on point selection. |
| `showHighlightLine` | `Boolean` | `true` | Enables selection highlight lines. |
| `showHighlightLineX` | `Boolean` | `true` | Enables the X-direction highlight line. |
| `showHighlightLineY` | `Boolean` | `true` | Enables the Y-direction highlight line. |
| `selectedEntry` | `Entry?` | `null` | Initial or externally supplied selection where supported. |
| `showPointValues` | `Boolean` | `false` | Shows values by data points or segments where supported. |
| `pointValueFormatter` | `(Entry) -> String?` | `null` | Formats point-value labels when shown. |
| `centerTitle` | `String?` | `null` | Center text for pie/donut charts. |
| `centerSubtitle` | `String?` | `null` | Secondary center text for pie/donut charts. |
| `enableZoom` | `Boolean` | `false` | Enables Zoom & Pan on chart types that implement those gestures. |
| `zoomScaleX` / `zoomScaleY` | `Float` | `1f` | Initial horizontal and vertical scale. |
| `panOffsetX` / `panOffsetY` | `Float` | `0f` | Initial horizontal and vertical pan offsets. |
| `showTooltipBorder` | `Boolean` | `true` | Renders a border line around the tooltip card. Set `false` for flat background. |
| `tooltipCornerRadiusDp` | `Float` | `8f` | Corner radius in DP for tooltip card overlays. |
| `tooltipPaddingXDp` | `Float` | `8f` | Horizontal inner padding in DP for tooltip cards. |
| `tooltipPaddingYDp` | `Float` | `4f` | Vertical inner padding in DP for tooltip cards. |
| `capNiceTicksAtMax` | `Boolean` | `true` | Caps upper Y-axis tick bound at data max to eliminate empty canvas space. |
| `animationDuration` | `Long` | `600L` | Entry animation duration in milliseconds. |
| `paddingDp` | `Float` | `16f` | Inner canvas padding in DP. |
| `showAxisLabels` | `Boolean` | `true` | Shows or hides numerical/text axis labels. |
| `xAxisLabelRotation` | `Float` | `0f` | X axis label rotation angle in degrees. |
| `xAxisLabelMaxLen` | `Int` | `12` | Maximum X-axis label length before truncation. |
| `xAxisFormatter` | `(Float) -> String?` | `null` | Custom X-axis label formatter. |
| `yAxisFormatter` | `(Float) -> String?` | `null` | Custom primary Y-axis label formatter. |
| `secondaryYAxisFormatter` | `(Float) -> String?` | `null` | Custom secondary Y-axis label formatter. |
| `xAxisStep` / `yAxisStep` | `Float?` | `null` | Optional custom tick spacing for each axis. |
| `useNiceTicks` | `Boolean` | `true` | Calculates clean, human-rounded tick intervals. |
| `forceIntegerTicks` | `Boolean` | `true` | Forces axis tick marks to be whole integers. |
| `capNiceTicksAtMax` | `Boolean` | `true` | Caps the upper Y-axis tick at the data maximum when nice ticks are used. |
| `valuePrefix` | `String` | `""` | Prefix attached to values (e.g., `"$"` or `"€"`). |
| `valueSuffix` | `String` | `""` | Suffix attached to values (e.g., `"%"`, `"/mo"`). |
| `compactNumberFormatting` | `Boolean` | `true` | Auto-formats large numbers (`1.5K`, `2.4M`). |
| `showMinMaxBadges` | `Boolean` | `false` | Displays floating `▲ Max` and `▼ Min` badges. |
| `showAverageLine` | `Boolean` | `false` | Draws a horizontal dashed average value line. |
| `averageLineColor` | `Int?` | `null` | Optional color override for the average line. |
| `referenceLines` | `List<ReferenceLine>` | `emptyList()` | List of horizontal threshold lines. |
| `targetZones` | `List<TargetZone>` | `emptyList()` | List of goal/alert target bands. |
| `showSecondaryYAxis` | `Boolean` | `false` | Enables right-side vertical axis for secondary series. |

`xAxisFormatter`, `yAxisFormatter`, `secondaryYAxisFormatter`, and `pointValueFormatter` are
Kotlin lambdas. `forceIntegerTicks` applies to generated ticks; `xAxisStep` and `yAxisStep` let you
provide explicit tick spacing. Axis and selection options are used only by chart types that render
the corresponding element.

---

## 🎨 2. Theme Presets (`KoraChartStyle`)

Kora Charts includes 3 built-in preset themes:

### 🌙 `KoraChartStyle.dark()` (Obsidian Midnight)
An elegant dark theme featuring slate navy backgrounds (`#0F172A`), electric cyan accents (`#38BDF8`), and translucent glass-style tooltips (`#D91E293B`).

```kotlin
val config = ChartConfig(style = KoraChartStyle.dark())
```

### 🖤 `KoraChartStyle.oledDark()` (Pitch Black)
Uses a deep dark background (`#12131C`) and translucent tooltips (`#D91A1B26`) for a dark AMOLED/OLED appearance.

```kotlin
val config = ChartConfig(style = KoraChartStyle.oledDark())
```

### ☀️ `KoraChartStyle.light()` (Clean Light Mode)
A bright, clean theme with pure white card backgrounds, subtle grid lines, high contrast, and 90% translucent dark tooltips (`#E60F172A`).

```kotlin
val config = ChartConfig(style = KoraChartStyle.light())
```

### 🎨 Custom Theme Configuration
You can instantiate `KoraChartStyle` directly to customize tooltip colors, borders, and crosshairs across all charts:

```kotlin
val customStyle = KoraChartStyle(
    cardBackgroundColor = Color.parseColor("#18181B"),
    cardBorderColor = Color.parseColor("#27272A"),
    gridColor = Color.parseColor("#27272A"),
    axisColor = Color.parseColor("#3F3F46"),
    labelTextColor = Color.parseColor("#A1A1AA"),
    titleTextColor = Color.parseColor("#FAFAFA"),
    tooltipBackgroundColor = Color.parseColor("#1E1B4B"),
    tooltipBorderColor = Color.parseColor("#818CF8"),
    tooltipTextColor = Color.WHITE,
    highlightLineColor = Color.parseColor("#818CF8")
)

val config = ChartConfig(
    style = customStyle,
    showTooltipBorder = true,
    tooltipCornerRadiusDp = 10f,
    tooltipPaddingXDp = 10f,
    tooltipPaddingYDp = 6f
)
```

---

## 📐 3. Reference Lines & Target Zones

### Threshold Lines (`ReferenceLine`)
Highlight a critical threshold (such as a budget ceiling or target goal) with a dashed line and label:

```kotlin
val budgetLine = ReferenceLine(
    value = 1500f,
    label = "Budget €1.5k",
    color = "#EF4444".toColorInt(), // Alert red
    isDashed = true,
    strokeWidthDp = 1.5f
)

val config = ChartConfig(
    referenceLines = listOf(budgetLine)
)
```

### Target Zones (`TargetZone`)
Shade a horizontal chart band between minimum and maximum Y values (e.g., a target or performance range):

```kotlin
val targetRange = TargetZone(
    minY = 800f,
    maxY = 1200f,
    label = "Ideal Target",
    color = "#10B981".toColorInt(), // Emerald green
    fillAlpha = 0.12f
)

val config = ChartConfig(
    targetZones = listOf(targetRange)
)
```
