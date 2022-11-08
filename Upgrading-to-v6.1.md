### ⚠️ This document relates to deprecated or obsolete SDK versions. For details regarding upgrading to the latest SDK version, consult the main [Upgrade Guide](https://github.com/iProov/android/wiki/Upgrade-Guide).

## Upgrading to v6.1

The `IProov.launch()` methods have been improved in three important ways.

+ Old deprecated `launch()` methods from v5.0 have been removed. These ones took a `listener: Listener` parameter. You can no longer use them. If you hadn't already updated please look below in _Upgrading to v5.1.0_ and to _Upgrading to v6.0 Multiple Listener callbacks_
+ Of the remaining three `launch()` methods from v5.1 onwards, these have been reduced to two since the `streamingUrl: String` parameter is now mandatory.
+ `launch()` methods can now throw a subset of `IProovException` (namely `ListenerNotRegisteredException`, `MultiWindowUnsupportedException`, `CaptureAlreadyActiveException`), under conditions known to prevent an IProov capture from starting at all. Therefore these methods now require exception handling (perhaps a `try {} catch {}`).

The use of `launch()` calls might look like this:

Kotlin
```kotlin
try {
    IProov.launch(context, streamingUrl, token)
} catch (ex: IProovException) {
    // Handle failure because of ListenerNotRegisteredException, MultiWindowUnsupportedException or CaptureAlreadyActiveException
}

try {
    IProov.launch(context, streamingUrl, token, options)
} catch (ex: IProovException) {
    // Handle failure because of ListenerNotRegisteredException, MultiWindowUnsupportedException or CaptureAlreadyActiveException
}
```
