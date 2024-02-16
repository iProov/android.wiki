# Certificate Pinning Updates to the iProov Android Biometric SDK - Feb 2024

If you are using iProov directly or indirectly in your app or library then you can immediately update to a newer patch version laid out below.

## Why do I need to?

If your connection does not use a reverse proxy then our default pinned certificates become invalid on 28th Dec 2024.

All apps will no longer be able to use iProov without this update.

Don't worry, even if you are using a reverse proxy or don't know, this update will not affect that, so you can add the version safely either way.

The patch versions below simply adds new certificates to our default certificates.

## How do I update?

It is an easy update: to add a direct dependency in your app to one of the new patch versions listed below.

Even if your security library depends indirectly on iProov, you can check your dependency tree and see what version of iProov it depends on.

Then you can pick the next highest version listed below and add the one line mentioned.

## Patches available

- 8.5.1
- 9.0.3

### For 9.0.3 - this is the latest release on master so just add it in the normal way as follows

`implementation 'com.iproov.sdk:iproov:9.0.3’`

### IMPORTANT For 8.5.1 you will need to access the special branch it is in using the following

`implementation 'com.iproov.sdk:iproov:8.5.1’`

```
repositories {
   maven {
      url "https://raw.githubusercontent.com/iProov/android/patch851/maven/"
   }
}
```