## Known issues in current SDK versions (12.1.1 and earlier)

### Express Liveness on unfolded foldable devices

**Affects:** Express Liveness in iProov Android SDK 12.1.1 and earlier, on foldable devices such as the Google Pixel Fold and Pixel 10 Pro Fold, when the device is unfolded.

**Does not affect:** Dynamic Liveness, which works on every screen and in every orientation of foldable devices (but see the note below).

#### Symptom

On the unfolded screen held upright, in its natural position, the user can usually complete a scan, but it is difficult, even when they follow the on-screen prompts to move closer.

On the unfolded screen rotated by 90°, the user cannot complete a scan. A red bar may also appear down one side of the screen.

#### Workaround

The user does not have to use the rotated unfolded screen. We recommend they complete the scan on the external screen, which has the shape of a normal phone screen. Alternatively, they can use the unfolded screen held upright, in its natural position.

A future release of the Android SDK will include a fix that improves this. As with Dynamic Liveness, we do not yet have enough data to say how well Express Liveness will perform on unfolded screens across large numbers of claims.

### Note on Dynamic Liveness

We do not yet have enough data to assess how well Dynamic Liveness performs on the large unfolded screen, where the brighter, larger display may affect the illumination of the face.

If you are affected, or would like to know more, please contact support.

## Known issues in SDK version (12.0.0 and 12.1.0) now FIXED in 12.1.1

#### `IllegalAccessError` in minified release builds with AGP 9.1 or newer

- **Affects:** iProov Android SDK when built with Android Gradle Plugin 9.1.0 or newer.
- **Does not affect:** debug builds, or any build with `minifyEnabled false`.

#### Symptom

A release build compiles and installs normally, then crashes on the first call into the iProov SDK:

```text
java.lang.IllegalAccessError: Class kotlin.collections.<a> extended by class <b> is inaccessible
```

The obfuscated class names vary between builds. The crash does not reproduce in debug builds.

#### Workaround

Add this line to your app's `proguard-rules.pro`:

```proguard
-keepnames class kotlin.**Kt__*
```

This stops R8 from moving Kotlin standard library internals between packages. It does not disable shrinking or obfuscation: unused classes are still removed, and your own code is unaffected.

#### Alternative for AGP 9.3 and newer

If you prefer a Gradle-side setting, AGP 9.3 introduced an `optimization` block:

```kotlin
android {
    optimization {
        enable = true
        packageScope = setOf("androidx.**", "kotlin.**", "kotlinx.**")
    }
}
```

## Known issues in SDK version (11.x)

We are aware of an issue with Firebase Crashlytics Gradle plugin which will cause a build failure when `nativeUpdateSymbolsEnabled` is set to true. 
It will be fixed in the next Firebase SDK release but in the meantime a workaround is available [here](https://github.com/firebase/firebase-android-sdk/issues/7780).
The workaroud has to be applied at app level

## Known issues in SDK version (10.x)

### Version 10.3.2 should not be used. Please use 10.4.0 or above

Please use the latest version available. In this case, an unexpected problem with 10.3.2 means we strongly recommend not using it, and instead use 10.4.0 and above.

## Known issues in SDK version (9.x)

### New pinned certificates patched (in 9.0.3)

Please look at [this page](https://github.com/iProov/android/wiki/New-Certificate-Patches) about updating for use past Dec 2024

### Proguard Issues Sometimes (in 9.0.0, 9.0.1, and 9.0.2)

Some customers have needed to add the following Proguard rules to overcome issues when obfuscating their app. This problem only happens with SDK 9.0.0, 9.0.1, and 9.0.2. In future releases, this will be in our consumer rules for your convenience.

```
-keep class kotlin.** { *; }
-keep class kotlinx.** { *; }
```

### Version 9.0.0 should not be used. Please use 9.0.1 and above

Please use the latest version available. In this case, an unexpected problem with 9.0.0 means we strongly recommend not using it, and instead use 9.0.1 and above.


## Unsupported Devices

* Huawei Rio