# 📋 `KMenu` Component Documentation

A multiplatform composable menu component for Kotlin apps, supporting Android and iOS platforms.

---

## 🔹 Overview

| Element   | Type        | Description                        |
|-----------|-------------|------------------------------------|
| `KMenu`   | Composable  | Platform-adaptive dropdown menu.  |

---

## 🧩 KMenu

**Definition**:  
A platform-aware menu UI component that displays a list of selectable items, with optional platform-specific icons and custom styling.

### Parameters

| Parameter      | Type                         | Default                        | Description                                                                 |
|----------------|------------------------------|--------------------------------|-----------------------------------------------------------------------------|
| `title`        | `String`                     | `"Hello"`                      | Title of the menu button or menu section.                                  |
| `iOSIcon`      | `String?`                    | `null`                         | SF Symbol icon name for iOS.                                               |
| `androidIcon`  | `DrawableResource?`          | `null`                         | Drawable resource for Android.                                             |
| `items`        | `List<KMenuItem>`            | –                              | List of items to be displayed in the menu.                                 |
| `onItemClick`  | `(KMenuItem) -> Unit`        | –                              | Callback when a menu item is selected.                                     |
| `modifier`     | `Modifier`                   | `Modifier`                     | Modifier for styling or layout.                                            |
| `colors`       | `KMenuColors`                | `KMenuDefaults.colors()`       | Colors for background, content, and disabled state.                        |

---

## 🧾 `KMenuItem`

Represents a single item in the menu.

| Property      | Type                  | Default   | Description                                          |
|---------------|-----------------------|-----------|------------------------------------------------------|
| `title`       | `String`              | –         | Text shown for the menu item.                       |
| `androidIcon` | `DrawableResource?`   | `null`    | Icon for Android (drawable resource).               |
| `iosIcon`     | `String?`             | `null`    | Icon for iOS (SF Symbol name).                      |
| `enabled`     | `Boolean`             | `true`    | Whether the item is enabled and clickable.          |

---

## 🎨 `KMenuColors`

Defines color configuration for the menu component.

| Property               | Type     | Description                                         |
|------------------------|----------|-----------------------------------------------------|
| `backgroundColor`      | `Color`  | Background color of the menu container.             |
| `contentColor`         | `Color`  | Color of active (enabled) text and icons.           |
| `disabledContentColor` | `Color`  | Color of disabled text and icons.                   |

---

## ⚙️ `KMenuDefaults`

Houses default color values for `KMenu`.

### `colors(...)`

| Parameter               | Type     | Default Value                 | Description                                         |
|--------------------------|----------|-------------------------------|-----------------------------------------------------|
| `backgroundColor`        | `Color`  | `PlatformColors.systemGray`   | Background color of the menu.                       |
| `contentColor`           | `Color`  | `PlatformColors.label`        | Content (text/icon) color for enabled state.        |
| `disabledContentColor`   | `Color`  | `contentColor.copy(alpha=0.4f)` | Content color when disabled.                     |

Returns a `KMenuColors` instance with the provided or default values.

---

## ✅ Usage Tips

- Platform-specific icons: use `androidIcon` for Android and `iOSIcon` for iOS.
- Disabled items will appear faded and won't trigger `onItemClick`.
- Customize colors by overriding the `colors` parameter with your theme.

```kotlin
KMenu(
    title = "Options",
    items = listOf(KMenuItem("Edit"), KMenuItem("Delete", enabled = false)),
    onItemClick = { item -> println("Selected: ${item.title}") }
)
```

---
