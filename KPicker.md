# 🔽 `KPicker` Component Documentation

A multiplatform (Android + iOS) simple wheel-style picker for Kotlin apps, useful for selecting a single item from a list.

---

## 🔹 Overview

| Element   | Type        | Description                        |
|-----------|-------------|------------------------------------|
| `KPicker` | Composable  | Platform-adaptive single item picker UI. |

---

## 🧩 KPicker

**Definition**:  
A lightweight picker component that displays a scrollable list of items and notifies when an item is selected. Suitable for date pickers, option selectors, and other similar UI elements.

### Parameters

| Parameter         | Type                         | Default             | Description                                                                 |
|------------------|------------------------------|---------------------|-----------------------------------------------------------------------------|
| `items`          | `List<String>`               | –                   | The list of items to be displayed in the picker.                           |
| `onItemSelected` | `(String) -> Unit`           | –                   | Callback function triggered when an item is selected.                      |
| `modifier`       | `Modifier`                   | `Modifier`          | Modifier to style or position the picker.                                  |
| `colors`         | `KPickerColors`              | `KPickerDefaults.colors()` | Defines text and background color for the picker.                          |

---

## 🎨 `KPickerColors`

Defines color configuration for the picker component.

| Property          | Type     | Description                                     |
|-------------------|----------|-------------------------------------------------|
| `backgroundColor` | `Color`  | Background color of the picker container.       |
| `textColor`       | `Color`  | Text color for picker items.                    |

---

## ⚙️ `KPickerDefaults`

Provides default color values for `KPicker`.

### `colors(...)`

| Parameter         | Type     | Default Value         | Description                                     |
|-------------------|----------|-----------------------|-------------------------------------------------|
| `backgroundColor` | `Color`  | `Color.LightGray`     | Background color for the picker container.      |
| `textColor`       | `Color`  | `Color.Black`         | Color of the picker items text.                 |

Returns a `KPickerColors` instance with the provided or default values.

---

## ✅ Usage Example

```kotlin
KPicker(
    items = listOf("Option A", "Option B", "Option C"),
    onItemSelected = { selected -> println("Selected: $selected") }
)
```

