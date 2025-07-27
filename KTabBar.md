# 🧭 `KTabBar` Component Documentation

A multiplatform (Android + iOS) composable tab bar for navigation between views.

---

## 🔹 Overview

| Element   | Type        | Description                            |
|-----------|-------------|----------------------------------------|
| `KTabBar` | Composable  | A customizable horizontal tab bar.     |

---

## 🧩 `KTabBar`

**Definition**:  
A composable tab bar that allows users to switch between different views using tabs. Fully customizable in terms of colors and icons.

### Parameters

| Parameter       | Type                    | Default                      | Description                                                        |
|------------------|-------------------------|------------------------------|--------------------------------------------------------------------|
| `modifier`       | `Modifier`              | `Modifier`                   | Modifier for layout and styling.                                   |
| `tabs`           | `List<KTabItem>`        | –                            | List of tab items to be displayed.                                 |
| `selectedIndex`  | `Int`                   | –                            | Index of the currently selected tab.                               |
| `onTabClick`     | `(Int) -> Unit`         | –                            | Callback triggered when a tab is clicked.                          |
| `colors`         | `KTabBarColors`         | `KTabBarDefaults.colors()`   | Colors for background and selected/unselected content.             |

---

## 🧱 `KTabItem`

Represents a single tab item with a title and platform-specific icons.

| Property     | Type              | Description                             |
|--------------|-------------------|-----------------------------------------|
| `title`      | `String`          | Text label for the tab.                 |
| `androidIcon`| `DrawableResource`| Icon resource for Android.              |
| `iosIcon`    | `String`          | System icon name for iOS.               |

---

## 🎨 `KTabBarColors`

Defines color configuration for the tab bar.

| Property                | Type    | Description                                       |
|-------------------------|---------|---------------------------------------------------|
| `backgroundColor`       | `Color` | Background color of the tab bar.                 |
| `selectedContentColor`  | `Color` | Color of content (text/icon) for selected tab.   |
| `unselectedContentColor`| `Color` | Color of content (text/icon) for unselected tabs.|

---

## ⚙️ `KTabBarDefaults`

Provides default color configurations for the tab bar.

### `colors(...)`

| Parameter                | Type    | Default Value              | Description                                        |
|--------------------------|---------|-----------------------------|----------------------------------------------------|
| `backgroundColor`        | `Color` | `PlatformColors.systemBackground` | Background of the tab bar.                     |
| `selectedContentColor`   | `Color` | `PlatformColors.systemBlue`       | Color of selected tab content.                 |
| `unselectedContentColor` | `Color` | `PlatformColors.systemGray`       | Color of unselected tab content.               |

Returns a `KTabBarColors` instance with specified or default values.

---

## ✅ Usage Example

```kotlin
KTabBar(
    tabs = listOf(
        KTabItem("Home", androidIcon = DrawableResource("ic_home"), iosIcon = "house"),
        KTabItem("Search", androidIcon = DrawableResource("ic_search"), iosIcon = "magnifyingglass")
    ),
    selectedIndex = 0,
    onTabClick = { index -> println("Selected tab: $index") },
    colors = KTabBarDefaults.colors()
)
