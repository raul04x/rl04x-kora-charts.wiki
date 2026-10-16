# 🖼️ Android XML Views Guide

The `rl04x-kora-views` module provides native Android `View` classes for developers using XML layout files and traditional Android View architectures.

---

## 📦 Available View Classes

| Chart Type | Java / Kotlin View Class |
| :--- | :--- |
| **Card Container** | `com.rl04x.koracharts.views.KoraChartCardView` |
| **Line Chart** | `com.rl04x.koracharts.views.KoraLineChartView` |
| **Bar Chart** | `com.rl04x.koracharts.views.KoraBarChartView` |
| **Horizontal Bar Chart** | `com.rl04x.koracharts.views.KoraHorizontalBarChartView` |
| **Donut / Pie Chart** | `com.rl04x.koracharts.views.KoraPieChartView` |
| **Stacked Bar Chart** | `com.rl04x.koracharts.views.KoraStackedBarChartView` |
| **Candlestick Chart** | `com.rl04x.koracharts.views.KoraCandlestickChartView` |
| **Radar / Spider Chart** | `com.rl04x.koracharts.views.KoraRadarChartView` |
| **Combined Chart** | `com.rl04x.koracharts.views.KoraCombinedChartView` |
| **Bubble Scatter Plot** | `com.rl04x.koracharts.views.KoraBubbleChartView` |

---

## 🎨 Customizable XML Attributes

You can configure chart appearance directly from your XML layout files (`res/layout/`) using the `app:` namespace:

### View Attributes (`KoraLineChartView`, `KoraBarChartView`, etc.):
* `app:kora_showGrid="true|false"`: Shows or hides horizontal grid lines (Default: `true`).
* `app:kora_showAxes="true|false"`: Shows or hides X and Y axis lines (Default: `true`).
* `app:kora_showLegend="true|false"`: Shows or hides dataset legend labels (Default: `true`).
* `app:kora_showAxisLabels="true|false"`: Shows or hides axis numerical/text labels (Default: `true`).
* `app:kora_isCurved="true|false"`: Enables smooth Bézier curves on line charts (Default: `false`).
* `app:kora_gradientFill="true|false"`: Enables gradient fill underneath line curves (Default: `false`).
* `app:kora_enableZoom="true|false"`: Enables pinch-to-zoom multi-touch gestures (Default: `false`).
* `app:kora_animationDuration="600"`: Initial entry animation duration in milliseconds (Default: `600`).

### Card Container Attributes (`KoraChartCardView`):
* `app:kora_cardTitle="Text"`: Main header title.
* `app:kora_cardSubtitle="Text"`: Optional header subtitle.
* `app:kora_cardBadgeText="Text"`: Text inside the top-right pill badge.

---

## 💻 Full Usage Example

### 1. XML Layout (`res/layout/activity_main.xml`)

```xml
<?xml version="1.0" encoding="utf-8"?>
<com.rl04x.koracharts.views.KoraChartCardView
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:id="@+id/chartCardView"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:layout_margin="16dp"
    app:kora_cardTitle="Performance Overview"
    app:kora_cardSubtitle="Monthly Activity (€)"
    app:kora_cardBadgeText="+24.5%">

    <com.rl04x.koracharts.views.KoraLineChartView
        android:id="@+id/lineChartView"
        android:layout_width="match_parent"
        android:layout_height="220dp"
        app:kora_showGrid="true"
        app:kora_showAxes="true"
        app:kora_isCurved="true"
        app:kora_gradientFill="true"
        app:kora_enableZoom="true"
        app:kora_animationDuration="600" />

</com.rl04x.koracharts.views.KoraChartCardView>
```

### 2. Kotlin Activity (`MainActivity.kt`)

```kotlin
import android.graphics.Color
import android.os.Bundle
import androidx.appcompat.app.AppCompatActivity
import com.rl04x.koracharts.core.model.*
import com.rl04x.koracharts.views.KoraChartCardView
import com.rl04x.koracharts.views.KoraLineChartView

class MainActivity : AppCompatActivity() {

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)

        val cardView = findViewById<KoraChartCardView>(R.id.chartCardView)
        val lineChartView = findViewById<KoraLineChartView>(R.id.lineChartView)

        // 1. Apply a theme style to the card container
        cardView.applyStyle(KoraChartStyle.dark())

        // 2. Build dataset
        val dataset = Dataset(
            entries = listOf(
                Entry(1f, 100f, "Week 1"),
                Entry(2f, 250f, "Week 2"),
                Entry(3f, 190f, "Week 3"),
                Entry(4f, 400f, "Week 4")
            ),
            label = "Performance",
            color = Color.parseColor("#38BDF8"),
            isCurved = true,
            gradientFill = true
        )

        // 3. Advanced configuration
        val config = ChartConfig(
            style = KoraChartStyle.dark(),
            valuePrefix = "€",
            showMinMaxBadges = true,
            showAverageLine = true
        )

        // 4. Set data and config
        lineChartView.setData(listOf(dataset), config)

        // 5. Register touch selection listener
        lineChartView.onPointSelectedListener = { x, y ->
            println("Point tapped: X=$x, Y=$y")
        }

        // 6. Pie Chart View listener & hole radius
        val pieChartView = findViewById<com.rl04x.koracharts.views.KoraPieChartView>(R.id.pieChartView)
        pieChartView.setHoleRadius(0.55f) // Donut mode (0.55f) or Pie mode (0f)
        pieChartView.onSliceSelectedListener = { entry ->
            println("Sector tapped: ${entry.label} = ${entry.y}")
        }
        pieChartView.onSliceSelectionChangedListener = { entry ->
            // Update surrounding UI for both selection and deselection (null).
            println(entry?.let { "Selected: ${it.label} = ${it.y}" } ?: "Selection cleared")
        }
    }
}
```

Small-slice callouts display only the category and percentage, shortening the category if needed to fit. When selected, a slice shows its full category name, formatted value, and percentage in the tooltip. `onSliceSelectionChangedListener` receives `null` when the selected slice is dismissed; `onSliceSelectedListener` continues to report selection events only.
