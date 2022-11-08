### ⚠️ This document relates to deprecated or obsolete SDK versions. For details regarding upgrading to the latest SDK version, consult the main [Upgrade Guide](https://github.com/iProov/android/wiki/Upgrade-Guide).

## Upgrading to v5.2.0

There is a new item added to the Reason enum called `CAPTURE_ALREADY_ACTIVE_ERROR`. The purpose of this error is to inform when the previous IProov is still running. The details are as follows:
  + IProov will still be running, after its Activity has closed and the user is returned to the calling Activity, until a terminating event is sent through the `IProov.Listener` (such events are: `onSuccess()`, `onError()`, `onCancelled()` and `onFailure()`).
  + If `IProov.launch()` is called before such a terminating event then `onError()` will be called with `Reason.CAPTURE_ALREADY_ACTIVE_ERROR`.
