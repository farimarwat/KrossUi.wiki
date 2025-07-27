# 🗨️ `KDialog` Component Documentation

A platform-aware dialog component for Kotlin Multiplatform apps, providing a standard alert dialog interface with customizable title, message, and actions.

---

## 🔹 Overview

| Element     | Type        | Description                                  |
|-------------|-------------|----------------------------------------------|
| `KDialog`   | Composable  | Shows a modal dialog with confirm/cancel.    |

---

## 🧩 KDialog

**Definition**:  
Displays a modal alert dialog with a title, message, and optional confirm/cancel buttons.

### Parameters

| Parameter     | Type         | Default       | Description                                               |
|---------------|--------------|---------------|-----------------------------------------------------------|
| `show`        | `Boolean`    | –             | Whether the dialog is visible.                            |
| `title`       | `String`     | –             | Title text displayed at the top of the dialog.            |
| `message`     | `String`     | –             | Main message body of the dialog.                          |
| `confirmText` | `String`     | `"OK"`        | Text for the confirm action button.                       |
| `cancelText`  | `String?`    | `null`        | Optional text for the cancel button (null = no cancel).   |
| `onConfirm`   | `() -> Unit` | –             | Callback invoked when the confirm button is clicked.      |
| `onCancel`    | `() -> Unit` | `{}`          | Callback for cancel button click (if provided).           |
| `onDismiss`   | `() -> Unit` | `{}`          | Callback when the dialog is dismissed (outside tap, etc). |

---

## ✅ Usage Tip

- To make the dialog appear, set `show = true`.
- If `cancelText` is `null`, the cancel button won’t be shown.
- Use `onDismiss` to handle outside-tap dismissals or back press.
