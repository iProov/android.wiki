This release has some important API changes: 

* Minimum SDK version has been increased to Android API 21 (Lollipop), this removes use of insecure TLS Versions

### Changes to the `IProov.Options` class:

* Clarifies options specific to assurance type
    - `Options.ui.notReadyTintColor` has moved to `Options.ui.genuinePresenceAssurance.notReadyTintColor`
    - `Options.ui.readyTintColor` has moved to `Options.ui.genuinePresenceAssurance.readyTintColor`
    - `Options.ui.progressBarColor` has moved to `Options.ui.genuinePresenceAssurance.progressBarColor`
    - `Options.ui.autoStartDisabled` has moved to `Options.ui.genuinePresenceAssurance.autoStartDisabled`

    - `Options.ui.primaryTintColor` has moved to `Options.ui.livenessAssurance.primaryTintColor`
    - `Options.ui.secondaryTintColor` has moved to `Options.ui.livenessAssurance.secondaryTintColor`
    
    - `Options.capture.maxPitch` has moved to `Options.capture.genuinePresenceAssurance.maxPitch`
    - `Options.capture.maxYaw` has moved to `Options.capture.genuinePresenceAssurance.maxYaw`
    - `Options.capture.maxRoll` has moved to `Options.capture.genuinePresenceAssurance.maxRoll`

* `options.network.disableCertificatePinning` has been removed. Pinning can be disabled by passing an empty array into `options.network.certificates`
* `IProov.Options.useLegacyConnectingUI` has been removed
* `IProov.Options.loadingTintColor` has been removed
* `IProov.Options.ui.scanLineDisabled` has been removed

### Exceptions
* `IProov.keyPair.sign` method now throws an `IProovException` instead of `KeyStoreManagerException`
* `KeyStoreManagerExceptions`, `LightingModelException` and `EncoderException` have been removed and are represented by `UnexpectedErrorException`

### Localisation Changes
- `iproov__error_encoder`, `iproov__error_lighting_model`, `iproov__error_keystore_manager_exception`, has been removed.
      
- `iproov__error_no_listener_exception` has been renamed to `iproov__error_listener_not_registered` and `iproov__error_invalid_options_error`, has been renamed to `iproov__error_invalid_options.
- Introduces new `iproov__error_unexpected_error`

