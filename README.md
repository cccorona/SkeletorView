# 💀 SkeletorView

One-line loading states for Android.  
Supports classic **Views** and **Jetpack Compose** with a clean, modern API.

```kotlin
// Views
myCardView.isLoading = true

// Compose
Modifier.skeleton(isLoading)
```

---

## ✨ Overview

SkeletorView is a lightweight skeleton/shimmer loading library for Android.

It provides:

- A single property for classical Views: `view.isLoading = true`
- A Modifier-based API for Compose: `Modifier.skeleton(isLoading)`
- A container-based API for full replacement: `SkeletonBox(isLoading) { … }`

No `<SkeletonLayout>` tags.  
No duplicated screens.  
No absurd setup.

---

## 🚀 Features (v0.1.0)

- ✔ One-line skeleton loading for any View  
- ✔ Compose `Modifier.skeleton()` shimmer overlay  
- ✔ Compose `SkeletonBox()` replacement mode  
- ✔ Zero-configuration defaults  
- ✔ Fully lightweight  
- ✔ Works with any UI component  

---

## 📦 Installation

(Maven Central / JitPack coming soon)

For now, clone the repo and include the module manually:

```gradle
dependencies {
    implementation(project(":skeletonview-core"))
}
```

---

## 🧱 Usage

### 1. Classic Views

#### Basic

```kotlin
binding.cardView.isLoading = true
binding.cardView.isLoading = false
```

#### Helpers

```kotlin
binding.cardView.showSkeleton()
binding.cardView.hideSkeleton()
```

Works on any `View` or `ViewGroup`.

---

### 2. Jetpack Compose

#### A) Modifier API (recommended)

```kotlin
Card(
    modifier = Modifier
        .fillMaxWidth()
        .padding(16.dp)
        .skeleton(isLoading)
) {
    Text("Hello Compose")
}
```

Perfect for lists, cards and simple overlays.

---

#### B) Replacement API: `SkeletonBox`

```kotlin
SkeletonBox(isLoading = state.loading) {
    ProfileContent(user)
}
```

Displays a shimmer block while loading, then renders content normally.

---

## 🔧 Configuration (Optional)

Global defaults (WIP):

```kotlin
object SkeletorConfig {
    var baseColor = Color(0xFFE6E6E6)
    var highlightAlpha = 0.35f
    var shimmerDuration = 1200
}
```

Planned enhancements:

- Dark mode adaptive colors  
- Prebuilt skeleton profiles  
- Auto-mimic of ViewGroup layouts  
- Named skeleton presets  

---

## 🧪 Sample App

A `sample` module will showcase:

- `isLoading` on classic Views  
- RecyclerView skeleton items  
- Compose examples (modifier + box)

Run:

```bash
./gradlew :sample:installDebug
```

---

## 🗺 Roadmap

- 🔹 Auto-mimic skeletons for ViewGroups  
- 🔹 Prebuilt skeleton layouts (avatar row, news card, product tile)  
- 🔹 Global theming configuration  
- 🔹 Advanced Compose shapes & presets  
- 🔹 More animation customization  

---

## 📄 License

MIT License  
See `LICENSE` for details.
