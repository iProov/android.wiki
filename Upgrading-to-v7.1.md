### ⚠️ This document relates to deprecated or obsolete SDK versions. For details regarding upgrading to the latest SDK version, consult the main [Upgrade Guide](https://github.com/iProov/android/wiki/Upgrade-Guide).

## Upgrading to v7.1

### Changes to certificate pinning

`options.network.certificates` has changed type from `Array<String>` to `Array<Object>`. It is now possible to pass a mixed array containing elements of either:

* `String` values (existing behaviour) - these will be treated as paths to the certificate (included in the raw folder).
* `byte[]` values (new behaviour) - these will be treated as the certificates themselves.
