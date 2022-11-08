### ⚠️ This document relates to deprecated or obsolete SDK versions. For details regarding upgrading to the latest SDK version, consult the main [Upgrade Guide](https://github.com/iProov/android/wiki/Upgrade-Guide).

## Upgrading to v5.2.2

### Exceptions

v5.2.2 improves `IProovException`s with subclasses and removes `Reason` enum for convenience.

+ `IProovException` has moved package from `com.iproov.sdk` to `com.iproov.sdk.core.exception`
	+ `Reason` enum replaced with Error string constants
+ New subclasses of `IProovException`, which are also found in `com.iproov.sdk.core.exception`, that encapsulate the new Error string constants
	+ `CameraException`
	+ `CameraPermissionException`
	+ `CaptureAlreadyActiveException`
	+ `EncoderException`
	+ `FaceDetectorException`
	+ `LightingModelException`
	+ `MultiWindowException`
	+ `ServerException`
	+ `StreamingException`
	+ `UnsupportedDeviceException`
