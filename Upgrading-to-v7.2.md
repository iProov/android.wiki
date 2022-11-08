### ⚠️ This document relates to deprecated or obsolete SDK versions. For details regarding upgrading to the latest SDK version, consult the main [Upgrade Guide](https://github.com/iProov/android/wiki/Upgrade-Guide).

## Upgrading to v7.2

As of 7.2.0, in the IProov.Options, `ui.promptTextColor` replaces `ui.footerTextColor`, which is now deprecated.

Uses Kotlin 1.6.10.

Requires your module `compileSdkVersion` to be Android API 31+.

If you require your `compileSdkVersion` to be 29+ you can add the following to your module's `gradle.build` file in the `defaultConfig` section:

`configurations.all {
    resolutionStrategy { force 'androidx.appcompat:appcompat:1.3.1' }
}`
