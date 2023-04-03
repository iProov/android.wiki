# Certificate Pinning Updates to the iProov Android Biometric SDK

If you are using iProov directly or indirectly in your app or library then you can immediately update to a newer patch version laid out below.

## Why do I need to?

If your connection does not use a reverse proxy then our default pinned certificates become invalid on 9th Dec 2023.

All apps will no longer be able to use iProov without this update.

Don't worry, even if you are using a reverse proxy or don't know, this update will not affect that, so you can add the version safely either way.

The patch versions below simply have a new certificate added to our default certificates, which extends your uninterrupted service until 2027.

## How do I update?

It is an easy update: to add a direct dependency in your app to one of the new patch versions listed below.

Even if your security library depends indirectly on iProov, you can check your dependency tree and see what version of iProov it depends on.

Then you can pick the next highest version listed below and add the one line mentioned.

## Patches available

- 6.4.3
- 6.5.3
- 7.1.1
- 7.3.1
- 7.5.1

### Add this line to your app/module build script (change version to suit)

`implementation 'com.iproov.sdk:iproov:6.4.3’`

### Add these lines to your repositories section in your build script

IMPORTANT: note these patches are in a "patches" branch and NOT on "master" hence "/patches/" in the url below. If you have code similar to below it is likely to have "/master/" instead and will need to be changed for these versions only.

```
repositories {
   maven {
      url "https://raw.githubusercontent.com/iProov/android/patches/maven/"
   }
}
```