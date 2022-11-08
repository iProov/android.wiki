### ⚠️ This document relates to deprecated or obsolete SDK versions. For details regarding upgrading to the latest SDK version, consult the main [Upgrade Guide](https://github.com/iProov/android/wiki/Upgrade-Guide).

## Upgrading to v7.0

### Support dropped for API Level 19
​
Minimum SDK version has been increased to Android API 21 (Lollipop), this removes use of insecure TLS Versions

### Changes to UI customization options
​
The paths of various UI customization options has been updated to separate the Genuine Presence and Liveness Assurance UI options:
​
| Old name | New name |
|--------|--------|
| `Options.ui.autoStartDisabled` | `Options.ui.genuinePresenceAssurance.autoStartDisabled` |
| `Options.ui.notReadyTintColor` | `Options.ui.genuinePresenceAssurance.notReadyTintColor` |
| `Options.ui.readyTintColor` | `Options.ui.genuinePresenceAssurance.readyTintColor` |
| `Options.ui.progressBarColor` | `Options.ui.genuinePresenceAssurance.progressBarColor` |
| `Options.ui.livenessTintColor` | `Options.ui.livenessAssurance.primaryTintColor` |
| `Options.ui.livenessScanningTintColor` | `Options.ui.livenessAssurance.secondaryTintColor` |

​
The following options have been removed:
​
| Removed options |
|-----------------|
| `Options.network.disableCertificatePinning`* |
| `Options.ui.useLegacyConnectingUI` |
| `Options.ui.loadingTintColor` |
| `Options.ui.scanLineDisabled` |


\* Pinning can be disabled by passing an empty array into `Options.network.certificates`

### Exceptions

* `IProov.keyPair.sign` method now throws an `IProovException` instead of `KeyStoreManagerException`
* `KeyStoreManagerException`, `LightingModelException` and `EncoderException` have been removed and are represented by `UnexpectedErrorException`
​
### Localisation changes
​
The following keys have been added, renamed or removed:
​
| Old key | New key |
|---|---|
| *New value* | `iproov__error_unexpected_error` |
| `iproov__error_no_listener_exception` | `iproov__error_listener_not_registered` |
| `iproov__error_invalid_options_error` | `iproov__error_invalid_options` |
| `iproov__error_encoder` | *Removed* |
| `iproov__error_lighting_model` | *Removed* |
| `iproov__error_keystore_manager_exception` | *Removed* |

