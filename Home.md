# 📊 Kora Charts Official Documentation

Welcome to the official wiki for **Kora Charts**, a modern, high-performance, and themeable Android charting library built natively for **Jetpack Compose** and **Android Views**.

---

## 🌟 Key Features

* **9 Chart Types Supported:** Line Chart, Vertical Bar Chart, Horizontal Bar Chart, Donut/Pie Chart, Stacked Bar Chart, Financial Candlestick Chart, Radar/Spider Web Chart, Combined Chart (Line + Bar), and Bubble Scatter Plot.
* **Full Hybrid Support:** Available for both **Jetpack Compose** (`rl04x-kora-compose`) and traditional **Android XML Views** (`rl04x-kora-views`).
* **Zero-Allocation Canvas Engine:** Refactored sub-renderers (`AxisGridRenderer`, `LegendRenderer`, `GlassTooltipRenderer`) with pre-allocated buffer recycling for zero Garbage Collection (GC) latency at 60/120 FPS.
* **Robust Edge-Case Math:** Protection against zero-variance flat datasets ($y = \text{const}$), single-entry series, empty datasets, and negative value ranges.
* **Mathematical Axis Scaling (*Nice Numbers*):** Built-in `AxisTickCalculator` engine generating clean, human-readable tick intervals ($1, 2, 5, 10, 20, 50, 100, \dots$) with zero empty canvas space (`capNiceTicksAtMax = true`).
* **Multi-Line Tooltips (`\n`):** Full support for newline-separated tooltip text rendered on top of the Canvas stack with perfect vertical centering.
* **Tap-to-Toggle Dismiss:** Tapping an active entry a second time (or tapping outside) immediately hides the tooltip card.
* **Multi-Row Flow Legend:** Stacked Bar and multi-series charts automatically wrap legend items into multiple rows to fit any number of segments.
* **2D Interactive Gestures:** Native multi-touch 2D Zoom & Pan gestures for independent X and Y axis exploration.
* **Touch Scrubbing & Inspection:** Continuous drag gesture with crosshair overlay lines and real-time floating tooltips.
* **Key Value Indicators:** Automatic floating badges for **Maximum** and **Minimum** values (`▲ Max`, `▼ Min`), plus a dashed **Average** line.
* **Reference Lines & Target Zones:** Dashed threshold lines (`ReferenceLine`) and translucent goal/alert bands (`TargetZone`).
* **Smart Formatting & Currency:** Automatic compact number formatting (`1.5K`, `2.4M`, `1B`), currency prefixes (`$`, `€`), and custom suffixes (`%`, `/mo`).
* **Dual Y-Axis Support:** Secondary vertical axis on the right side for datasets requiring independent scaling.
* **Preset & Custom Themes:** Built-in **Midnight Dark**, **OLED Pitch Black**, and **Light Mode** presets with automatic Google WCAG 2.1 text contrast.
* **TalkBack Accessibility:** Structured Compose semantics summaries (`Role.Image`) and dynamic Android View content descriptions for screen readers.

---

## 🗺️ Documentation Map

| Section | Description |
| :--- | :--- |
| **[🚀 Getting Started](Getting-Started)** | Installation via JitPack, Gradle setup, and quick integration examples. |
| **[⚡ Jetpack Compose Guide](Jetpack-Compose-Guide)** | Detailed usage guide for all Compose chart composables and `KoraChartCard`. |
| **[🖼️ Android XML Views Guide](XML-Views-Guide)** | Integration into XML layouts, custom `app:kora_*` attributes, and Kotlin/Java APIs. |
| **[🛠️ Configuration & Styling](Configuration-and-Styling)** | Complete reference for `ChartConfig`, `KoraChartStyle` theme presets, and axis formatting. |
| **[📈 Chart Types Reference](Chart-Types-Reference)** | Data models (`Dataset`, `Entry`, `CandlestickEntry`, etc.) and code snippets for all 9 chart types. |
| **[👆 Gestures & Interactivity](Interactivity-and-Gestures)** | Touch events, crosshair inspection, 2D Zoom & Pan, tooltips, and accessibility. |

---

## 🏗️ Module Architecture

Kora Charts is built using a decoupled three-module architecture:

```mermaid
flowchart TD
    App[Your Android App] --> ComposeModule[rl04x-kora-compose]
    App --> ViewsModule[rl04x-kora-views]
    ComposeModule --> CoreModule[rl04x-kora-core]
    ViewsModule --> CoreModule[rl04x-kora-core]
    CoreModule --> Canvas[Android Graphics Canvas Engine]
```

1. **`rl04x-kora-core`**: Pure Kotlin core engine handling range calculations (`ChartEngine`), axis tick math (`AxisTickCalculator`), data models, and Canvas renderers.
2. **`rl04x-kora-compose`**: Native `Composable` components ready for modern Jetpack Compose UIs.
3. **`rl04x-kora-views`**: Custom `View` classes for legacy Android projects and XML layout architectures.
