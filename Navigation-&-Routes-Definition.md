The navigation system is string-based, centralized in the `:core:ui` module.

## Defining a Route
Add a const val in `Routes.kt`. This acts as the unique key for the destination.

```kotlin
object Routes {
    const val MAIN = "main"
    const val SETTINGS = "settings"
    const val SETTINGS_DEFAULT_CURRENCY = "settings_default_currency"
}
```

## Registering the Route
1.  **Feature Module:** Create a navigation extension function (e.g., `SettingsNavigation.kt`).
2.  **Graph Construction:** Add the composable to the graph.

```kotlin
fun NavGraphBuilder.settingsGraph() {
    composable(Routes.SETTINGS_DEFAULT_CURRENCY) {
        DefaultCurrencyFeature()
    }
}
```

## Adding to the App
In `AppNavHost.kt`, call the feature graph function:

```kotlin
NavHost(...) {
    // ...
    settingsGraph()
}
```