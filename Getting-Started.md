# 🚀 Getting Started & Installation

This guide explains how to add **Kora Charts** to your Android project using Gradle and Maven Central.
The library modules support Android **minSdk 21**.

---

## 📦 1. Configure Maven Central

Make sure Maven Central is listed in dependency resolution repositories in `settings.gradle.kts`:

```kotlin
dependencyResolutionManagement {
    repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
    repositories {
        google()
        mavenCentral()
    }
}
```

---

## 🛠️ 2. Add Gradle Dependencies

Add the UI integration or integrations you need; Compose and Views can be used together. Each UI
module depends on the core module, so adding it separately is optional:

```kotlin
dependencies {
    // Jetpack Compose
    implementation("io.github.raul04x:rl04x-kora-compose:1.0.2")

    // Traditional Android Views (add this as well if your app uses both integrations)
    implementation("io.github.raul04x:rl04x-kora-views:1.0.2")

    // Optional when you need the core API without a UI integration
    // implementation("io.github.raul04x:rl04x-kora-core:1.0.2")
}
```

---

## ⚡ 3. Quick Start Example (Jetpack Compose)

Here is a basic example rendering a smooth Line Chart wrapped inside a container card using dark
theme:

```kotlin
import androidx.compose.foundation.layout.*
import androidx.compose.runtime.*
import androidx.compose.ui.Modifier
import androidx.compose.ui.unit.dp
import androidx.core.graphics.toColorInt
import com.rl04x.koracharts.compose.KoraChartCard
import com.rl04x.koracharts.compose.KoraLineChart
import com.rl04x.koracharts.core.model.*

@Composable
fun QuickStartChartExample() {
    // 1. Create dataset
    val salesDataset = Dataset(
        entries = listOf(
            Entry(1f, 120f, "Jan"),
            Entry(2f, 250f, "Feb"),
            Entry(3f, 180f, "Mar"),
            Entry(4f, 390f, "Apr"),
            Entry(5f, 420f, "May")
        ),
        label = "Sales 2026",
        color = "#14B8A6".toColorInt(),
        isCurved = true,
        gradientFill = true
    )

    // 2. Configure chart options
    val config = ChartConfig(
        style = KoraChartStyle.dark(),
        showGrid = true,
        useNiceTicks = true,
        valuePrefix = "$"
    )

    // 3. Render inside a card container
    KoraChartCard(
        title = "Sales Summary",
        subtitle = "First Half ($)",
        badgeText = "+18.5%",
        chartHeight = 220.dp,
        style = config.style
    ) {
        KoraLineChart(
            datasets = listOf(salesDataset),
            config = config,
            modifier = Modifier.fillMaxSize()
        )
    }
}
```

---

## 🖼️ 4. Quick Start Example (Android XML Views)

If you are working with traditional XML layouts and Kotlin/Java:

### XML Layout (`res/layout/activity_main.xml`):

```xml
<?xml version="1.0" encoding="utf-8"?>
<com.rl04x.koracharts.views.KoraChartCardView
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto" android:layout_width="match_parent"
    android:layout_height="wrap_content" android:layout_margin="16dp"
    app:kora_cardTitle="Sales Summary" app:kora_cardSubtitle="First Half ($)"
    app:kora_cardBadgeText="+18.5%">

    <com.rl04x.koracharts.views.KoraLineChartView android:id="@+id/lineChartView"
        android:layout_width="match_parent" android:layout_height="220dp" app:kora_showGrid="true"
        app:kora_showAxes="true" app:kora_isCurved="true" app:kora_gradientFill="true" />

</com.rl04x.koracharts.views.KoraChartCardView>
```

### Kotlin Code (`MainActivity.kt`):

```kotlin
val lineChartView = findViewById<KoraLineChartView>(R.id.lineChartView)

val dataset = Dataset(
    entries = listOf(
        Entry(1f, 120f, "Jan"),
        Entry(2f, 250f, "Feb"),
        Entry(3f, 180f, "Mar"),
        Entry(4f, 390f, "Apr")
    ),
    label = "Sales 2026",
    color = Color.parseColor("#14B8A6")
)

lineChartView.setData(listOf(dataset))
```

---

## ➡️ Next Steps

* Explore the **[Jetpack Compose Guide](Jetpack-Compose-Guide)** to see the chart composables.
* Check the **[Android XML Views Guide](XML-Views-Guide)** for XML attributes and View APIs.
* Learn how to customize colors, axes, and target bands in
  **[Configuration & Styling](Configuration-and-Styling)**.
