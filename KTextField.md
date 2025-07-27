# ✏️ `KTextField` Component Documentation

A simple and customizable cross-platform text field component for Kotlin Multiplatform projects.

---

## 🔹 Overview

| Element        | Type        | Description                                                  |
|----------------|-------------|--------------------------------------------------------------|
| `KTextField`   | Composable  | Renders a cross-platform text input field.                  |
| `KTextFieldColors` | Data Class | Holds color settings for the text field.               |
| `KTextFieldDefaults` | Object | Provides default color configurations.                  |

---

## 🧩 KTextField

**Definition**:  
A composable text input field that adapts to both Android and iOS, with styling and placeholder support.

### Parameters

| Parameter       | Type                    | Description                                                   |
|----------------|-------------------------|---------------------------------------------------------------|
| `modifier`      | `Modifier`              | Modifier to style layout.                                     |
| `value`         | `String`                | Current text input value.                                     |
| `onValueChange` | `(String) -> Unit`      | Callback for handling text changes.                           |
| `placeholder`   | `String`                | Placeholder text when input is empty.                         |
| `colors`        | `KTextFieldColors`      | Color configuration for background, text, and border.         |

---

## 🎨 KTextFieldColors

Defines the visual appearance of the text field component.

### Properties

| Property         | Type    | Description                                |
|------------------|---------|--------------------------------------------|
| `background`     | `Color` | Background color of the text field.        |
| `textColor`      | `Color` | Color of the input text.                   |
| `placeholderColor` | `Color` | Color of the placeholder text.            |
| `borderColor`    | `Color` | Border color of the text field.            |

---

## ⚙️ KTextFieldDefaults

Provides a helper to create color configurations easily.

### 🎛️ colors(...)

Returns a `KTextFieldColors` instance with optional custom overrides.

| Parameter         | Type    | Default Value         | Description                          |
|------------------|---------|-----------------------|--------------------------------------|
| `background`     | `Color` | Theme based           | Text field background color.         |
| `textColor`      | `Color` | Theme based           | Text color.                          |
| `placeholderColor` | `Color` | Gray                  | Color of the placeholder text.       |
| `borderColor`    | `Color` | Light gray            | Border color.                        |

---

## ✅ Usage Tip

- Use `modifier.fillMaxWidth()` to make it expand across the screen width.
- Apply padding for better spacing.
- Change colors using `KTextFieldDefaults.colors(...)` to match your app theme.
