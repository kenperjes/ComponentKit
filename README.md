# ComponentKit

**ITEW4 – Mobile Programming 2**  
Laboratory Activity: Reusable, Material 3-Themed Component Set

## Project Overview

ComponentKit is an Android application designed to demonstrate reusable UI components using Kotlin, Jetpack Compose, and Material Design 3. It features a centralized theme, light and dark mode support, dynamic colors, state hoisting, and smooth UI animations. The showcase screen brings the components together in a single interactive interface.

## Features

- **Custom Material 3 Theme:** Centralized color schemes, typography, and shapes.
- **Dynamic Color:** Wallpaper-based colors on Android 12 and above, with custom theme fallback on older devices.
- **KitButton:** Reusable filled, tonal, and outlined buttons.
- **KitTextField:** Text input with error-message support and name validation.
- **StatusChip:** Animated transitions between Pending, Active, and Done statuses.
- **KitCard:** Expandable card with animated content visibility and arrow rotation.
- **KitSearchBar:** Additional reusable search field with an animated clear button.
- **Light and Dark Previews:** Compose previews for each reusable component.
- **State Preservation:** Screen state managed using `rememberSaveable`.

## Technologies Used

| Technology | Purpose |
| --- | --- |
| Kotlin | Application programming language |
| Jetpack Compose | Declarative user interface |
| Material Design 3 | Theming and UI components |
| Material Theme Builder | Custom color palette generation |
| Android Studio | Development and testing |
| Git and GitHub | Version control |

## Project Structure

```text
app/src/main/java/<package>/
├── MainActivity.kt
└── ui/
    ├── theme/
    │   ├── Color.kt
    │   ├── Type.kt
    │   ├── Shape.kt
    │   └── Theme.kt
    ├── components/
    │   ├── KitButton.kt
    │   ├── KitTextField.kt
    │   ├── KitCard.kt
    │   ├── StatusChip.kt
    │   ├── ThemePreviews.kt
    │   └── KitSearchBar.kt
    └── showcase/
        └── ComponentShowcaseScreen.kt
```

## How to Run

1. Clone or download this repository.
2. Open the project in Android Studio.
3. Wait for Gradle synchronization to finish.
4. Connect an Android device or start an emulator.
5. Click **Run** to launch the application.

> Android 12 (API 31) or newer is required to demonstrate dynamic color. Older supported devices use the custom color scheme.

## Screenshots

<!-- Add your actual screenshots to the screenshots folder using the filenames below. -->

| Light Mode | Dark Mode |
| --- | --- |
| ![Light mode](screenshots/01_Light_Mode.png) | ![Dark mode](screenshots/02_Dark_Mode.png) |

| Dynamic Color | Expanded Card |
| --- | --- |
| ![Dynamic color](screenshots/03_Dynamic_Color.png) | ![Expanded card](screenshots/04_Expanded_Card.png) |

## Learning Outcomes

This activity demonstrates how to build stateless, reusable composables that accept a `Modifier`, obtain styling from `MaterialTheme`, and communicate changes through callbacks. It also demonstrates state hoisting, dynamic color compatibility, Compose animations, and light and dark mode testing.

## Developer

**Name:** [Your Name]  
**Course and Section:** [Your Course and Section]

## References

- [Material Design 3 in Compose](https://developer.android.com/develop/ui/compose/designsystems/material3)
- [Material Theme Builder](https://material-foundation.github.io/material-theme-builder/)
- [State Hoisting](https://developer.android.com/develop/ui/compose/state-hoisting)
- [Animations in Compose](https://developer.android.com/develop/ui/compose/animation/introduction)
- [Compose Previews](https://developer.android.com/develop/ui/compose/tooling/previews)
