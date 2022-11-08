### ⚠️ This document relates to deprecated or obsolete SDK versions. For details regarding upgrading to the latest SDK version, consult the main [Upgrade Guide](https://github.com/iProov/android/wiki/Upgrade-Guide).

## Upgrading to v5.1.0

### Launching the SDK

The `launch()` method in 5.0.0 which passed the listener as the final parameter has been deprecated in favor of a `launch()` method without the listener. All other parameters remain the same, You should now register the listener with a call to `IProov.registerListener(listener)` in your Activity `onCreate()` method, and call `IProov.unregisterListener()` in `onDestroy()`. Consult the README for further details.

### Logo image API change

`Options.ui.logoImage` has been removed and replaced with two new options:
- `Options.ui.logoImageResource` - pass a drawable resource ID
- `Options.ui.logoImageDrawable` - pass a drawable directly
