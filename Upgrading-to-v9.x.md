### Updating Options

Options has changed from a data class to a class. This makes it easier for us to add new features in a non-breaking way between major releases. Thus, in version 9.x you will need to change to using an empty constructor (e.g. `Options()`) and assign top level values using dot-field assignments instead. Also, in 9.x, we have removed the deprecated "pose" values from the GPA options (maxRoll, maxPitch and maxYaw), which were only used by the ML-Kit Face Detector (also removed, see below).

### Moved to Subject Public Key Info (SPKI) for SSL Certificate Pinning

Previously, the `certificates` Option was a list of either certificates or resources containing certificates. In 9.x, this has changed to a list of SPKIs of certificates, which significantly improves the usefulness and flexibility of certificate pinning. If you were using certificate pinning before then please change to providing the much shorter SPKI strings instead of the whole certificates, otherwise, you do not have to worry about this change at all.

### Failures change to Errors

From 9.x, the two Failure codes "user_timeout" and "not_supported" will be received as Errors as `ServerException`, since they both represent an incompletion of the scan, which is more suited to Errors.

### New Failure Code

"multiple_faces" has been added as a new Failure Code in LA. Translations are provided as usual.

### Alternative Face Detectors have been removed

It was determined that the alternative face detectors "Blazeface" and "ML-Kit" were too large and not being used, so this feature was previously [deprecated](https://github.com/iProov/android/wiki/Alternative-Face-Detectors-(Deprecated-in-v8)). In 9.x, this option `faceDetector` and the two additional libraries have been removed.