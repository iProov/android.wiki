## Known issues in the latest SDK version

#### MOB-588: `NullPointerException: Attempt to invoke virtual method 'void com.iproov.sdk.graphics.iproov.for.break.do(float)' on a null object reference`

Seems to affect Huawei P30 Lite only. Unknown steps to reproduce, this is currently under investigation.

> 💡 If you have any additional insights to provide regarding the above issues, please [contact support](mailto:support@iproov.com), referencing the MOB number.

## Increased false-reject rate for Liveness Assurance in SDK v6.2.0 to v6.3.1 (inclusive)

SDK v6.4.0 resolves an issue where the streamed video quality could be lower than expected, resulting in an increased false-reject rate for Liveness Assurance claims. All customers are advised to upgrade to v6.4.0 or newer.

## Unsupported Devices

* Huawei Rio