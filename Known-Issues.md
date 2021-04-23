## Known issues in the latest SDK version

#### MOB-585: `java.lang.IllegalStateException: Session has been closed; further changes are illegal.`

We have seen this crash occur rarely on the Xiaomi Mi Mix 2 by launching the SDK and then hitting the back button immediately, before the camera has fully opened. In this case, the crash occurs in about 1 in 20 occurrences of this combination of events. We have not been able to reproduce it on any other devices and are investigating further.

#### MOB-586: `java.lang.IllegalStateException: Error launching iProov. A common cause of this error is launching iProov from an Activity with android:launchMode="singleInstance"`

We have found that this crash can be incorrectly triggered even when iProov is not launched from a `singleInstance` Activity, by launching iProov from your app and then closing your app before the iProov UI appears. In this case, when opening the task switcher, and re-selecting your app, the SDK will crash as Android will attempt to re-launch the iProov activity without there being an iProov session in progress.

Fixing this issue requires architectural changes to the iProov SDK and min SDK level of 21+, and so a fix will likely only be included in the next major release of the SDK.

#### MOB-588: `NullPointerException: Attempt to invoke virtual method 'void com.iproov.sdk.graphics.iproov.for.break.do(float)' on a null object reference`

Seems to affect Huawei P30 Lite only. Unknown steps to reproduce, this is currently under investigation.

> If you have any additional insights to provide to the above issues, please [contact support](mailto:support@iproov.com), referencing the MOB number.

## Increased false-reject rate for Liveness Assurance in SDK v6.2.0 to v6.3.1 (inclusive)

SDK v6.4.0 resolves an issue where the streamed video quality could be lower than expected, resulting in an increased false-reject rate for Liveness Assurance claims. All customers are advised to upgrade to v6.4.0 or newer.

## Android SDK 5.0.0

## Unsupported Devices

* Huawei Rio

## Devices With Issues

* **Device Too Close Issue** - Consumer need for "selfie" cameras without "selfie sticks" is leading to more front cameras with wider angle lenses. This in turn leads to the problem that users of IProov have to bring the screen unsatisfyingly close to their face. Many devices with wider angled lenses are still acceptable, but could be better. To address this, we are building a "zoom" feature that will simply compensate and allow users to move the phone farther away. Until this deceptively simple feature is perfected and released, it is worth noting that the following devices are known to be particularly badly affected:

  + LG Q6
  + LG K10

# Face oval remains grey with "Starting detector..." feedback message on Android SDK 4.4.0

One of the initial face detection steps makes use of Google Vision face detection, which may require additional Google Play Services assets to be downloaded from the Play store. In real-world use, these will be fetched seamlessly where not already present on the device - usually during app installation itself, or if not this will happen the first time iProov is run. However in testing, running over USB can cause this installation step to be bypassed, meaning the required assets are never downloaded. To fix this, navigate to the Google Play Store app on any affected device while connected to WiFi and power, and perform any updates available (especially any related to Google Play Services).

If that doesn't work, please check that there is sufficient storage on your device to install required Play store components. You may also need to uninstall and/or clear cache and data of the Play Services app, accessible by enabling "show system services" from within the device App settings.

Also, ensure the following is present in your app's AndroidManifest.xml, inside the Application tags:


```xml
<meta-data
    android:name="com.google.android.gms.vision.DEPENDENCIES"
    android:value="face" />
```

If this does not resolve the issue, try downloading the IProov demo application from https://play.google.com/store/apps/details?id=com.iproov - that will ensure the required dependencies are updated.

If the IProov demo displays the same issue, please try locating the Google Play Services app from your device settings, and clear all data (not just the cache, but all data to do with Google Play Services). Then re-launch the app on Wifi and begin IProoving - after a few minutes the required dependencies should be re-downloaded and the "starting detector" message will clear.

# Camera permission blocked by screen overlay on Android 6.x

On devices running Android 6.x, the first time you iProov the user will be prompted to `Allow iProov to take pictures and record video`. If the user is running an app with an active Screen Overlay (for example, the Facebook Messenger "Chat Heads" feature), then on tapping `Allow` an additional prompt will notify that `To change this permission setting, you first have to turn off the screen overlay from Settings > Apps`. This second prompt includes a link to `Open Settings`, from where the user will have to disable the active overlay, before returning to iProov and trying again. Alternatively, the user may be able to simply dismiss the overlay, for example in the case of Facebook Messenger they can dismiss this by dragging the Chat Heads icon.

This is not a bug, simply an unfortunate bit of UX on the part of Android itself, which has been changed in versions 7+.