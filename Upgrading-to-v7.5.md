### ⚠️ This document relates to deprecated or obsolete SDK versions. For details regarding upgrading to the latest SDK version, consult the main [Upgrade Guide](https://github.com/iProov/android/wiki/Upgrade-Guide).

## Upgrading to v7.5

There are new options added as listed below. You do not need to add these as their default states will leave you unaffected.
- options.ui.closeButtonImageResource = -1 // default indicates: do not override standard default back arrow
- options.ui.closeButtonImageDrawable = null // default indicates: do not override closeButtonImageResource or the standard default back arrow
- options.ui.closeButtonTintColor = Color.WHITE // default color for the button's image

## Upgrading to v7.4

There are new options added as listed below. You do not need to add these as their default states will leave you unaffected.
- options.ui.floatingPromptRoundedCorners = true // Determines whether the floating prompt box has rounded corners or not
- options.ui.genuinePresenceAssurance.notReadyOverlayStrokeColor = null
- options.ui.genuinePresenceAssurance.readyOverlayStrokeColor = null
- options.ui.genuinePresenceAssurance.notReadyFloatingPromptBackgroundColor = null
- options.ui.genuinePresenceAssurance.readyFloatingPromptBackgroundColor = null
- options.ui.livenessAssurance.overlayStrokeColor = null
- options.ui.livenessAssurance.floatingPromptBackgroundColor = null