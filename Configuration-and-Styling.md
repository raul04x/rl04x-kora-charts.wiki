# 🛠️ Configuration & Styling

All visual and functional customization in Kora Charts is driven by two immutable configuration models: **`ChartConfig`** (functional options and data formatting) and **`KoraChartStyle`** (color scheme and themes).

---

## ⚙️ 1. `ChartConfig` Model

`ChartConfig` controls interactive elements, formatters, reference lines, target zones, and axis behavior.

| Property | Type | Default Value | Description |
| :--- | :--- | :--- | :--- |
| `style` | `KoraChartStyle` | `KoraChartStyle.dark()` | Color theme applied to the chart. |
| `showGrid` | `Boolean` | `true` | Shows or hides horizontal grid lines. |
| `showVerticalGrid` | `Boolean` | `false` | Shows or hides vertical grid lines. |
| `showAxes` | `Boolean` | `true` | Shows X and Y axis lines. |
| `showLegend` | `Boolean` | `true` | Shows dataset legend labels. |
| `showTooltip` | `Boolean` | `true` | Displays floating card tooltip on point selection. |
| `animationDuration` | `Long` | `600L` | Entry animation duration in milliseconds. |
| `paddingDp` | `Float` | `16f` | Inner canvas padding in DP. |
| `showAxisLabels` | `Boolean` | `true` | Shows or hides numerical/text axis labels. |
| `xAxisLabelRotation` | `Float` | `0f` | X axis label rotation angle in degrees. |
| `useNiceTicks` | `Boolean` | `true` | Calculates clean, human-rounded tick intervals. |
| `forceIntegerTicks` | `Boolean` | `true` | Forces axis tick marks to be whole integers. |
| `valuePrefix` | `String` | `""` | Prefix attached to values (e.g., `"$"` or `"€"`). |
| `valueSuffix` | `String` | `""` | Suffix attached to values (e.g., `"%"`, `"/mo"`). |
| `compactNumberFormatting` | `Boolean` | `true` | Auto-formats large numbers (`1.5K`, `2.4M`). |
| `showMinMaxBadges` | `Boolean` | `true` | Displays floating `▲ Max` and `▼ Min` badges. |
| `showAverageLine` | `Boolean` | `false` | Draws a horizontal dashed average value line. |
| `referenceLines` | `List<ReferenceLine>` | `emptyList()` | List of horizontal threshold lines. |
| `targetZones` | `List<TargetZone>` | `emptyList()` | List of goal/alert target bands. |
| `showSecondaryYAxis` | `Boolean` | `false` | Enables right-side vertical axis for secondary series. |

---

## 🎨 2. Theme Presets (`KoraChartStyle`)

Kora Charts includes 3 built-in preset themes:

### 🌙 `KoraChartStyle.dark()` (Obsidian Midnight)
An elegant dark theme featuring slate navy backgrounds (`#0F172A`) and electric cyan accents (`#38BDF8`).

```kotlin
val config = ChartConfig(style = KoraChartStyle.dark())
```

### 🖤 `KoraChartStyle.oledDark()` (Pitch Black)
Designed specifically for AMOLED/OLED displays using deep dark backgrounds (`#12131C`) to maximize battery savings.

```kotlin
val config = ChartConfig(style = KoraChartStyle.oledDark())
```

### ☀️ `KoraChartStyle.light()` (Clean Light Mode)
A bright, clean theme with pure white card backgrounds, subtle grid lines, and high contrast.

```kotlin
val config = ChartConfig(style = KoraChartStyle.light())
```

### 🎨 Custom Theme
You can instantiate `KoraChartStyle` directly by supplying custom HEX color integers:

```kotlin
val customStyle = KoraChartStyle(
    cardBackgroundColor = Color.parseColor("#18181B"),
    cardBorderColor = Color.parseColor("#27272A"),
    gridColor = Color.parseColor("#27272A"),
    axisColor = Color.parseColor("#3F3F46"),
    labelTextColor = Color.parseColor("#A1A1AA"),
    titleTextColor = Color.parseColor("#FAFAFA"),
    tooltipBackgroundColor = Color.parseColor("#27272A"),
    highlightLineColor = Color.parseColor("#F43F5E")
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
Shade a vertical range between minimum and maximum Y values (e.g., target glucose level or performance band):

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
