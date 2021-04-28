## Known issues in the latest SDK version

#### MOB-585: `java.lang.IllegalStateException: Session has been closed; further changes are illegal.`

We have seen this crash occur rarely on the Xiaomi Mi Mix 2 by launching the SDK and then hitting the back button immediately, before the camera has fully opened. In this case, the crash occurs in about 1 in 20 occurrences of this combination of events. We have not been able to reproduce it on any other devices and are investigating further.

#### MOB-586: `java.lang.IllegalStateException: Error launching iProov. A common cause of this error is launching iProov from an Activity with android:launchMode="singleInstance"`

We have found that this crash can be incorrectly triggered even when iProov is not launched from a `singleInstance` Activity, by launching iProov from your app and then closing your app before the iProov UI appears. In this case, when opening the task switcher, and re-selecting your app, the SDK will crash as Android will attempt to re-launch the iProov activity without there being an iProov session in progress.

Fixing this issue requires architectural changes to the iProov SDK and min SDK level of 21+, and so a fix will likely only be possible in the next major release of the SDK.

#### MOB-588: `NullPointerException: Attempt to invoke virtual method 'void com.iproov.sdk.graphics.iproov.for.break.do(float)' on a null object reference`

Seems to affect Huawei P30 Lite only. Unknown steps to reproduce, this is currently under investigation.

#### MOB-591: Claim won't start on Sony Xperia XA1

There is a known issue where the SDK is unable to find a face, and therefore the claim is unable to start. At present this is only known to affect the Sony Xperia XA1, and only Sony software version 48.1.A.2.112, however it is quite possible that other devices/software versions are also affected. This issue will be fixed in the next release.

> 💡 If you have any additional insights to provide regarding the above issues, please [contact support](mailto:support@iproov.com), referencing the MOB number.

## Increased false-reject rate for Liveness Assurance in SDK v6.2.0 to v6.3.1 (inclusive)

SDK v6.4.0 resolves an issue where the streamed video quality could be lower than expected, resulting in an increased false-reject rate for Liveness Assurance claims. All customers are advised to upgrade to v6.4.0 or newer.

## Unsupported Devices

* Huawei Rio