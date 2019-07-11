# Upgrade Guide

>NOTE FOR ECLIPSE USERS: The SDK is packaged in AAR format. Android Studio (which is now the main Android development environment being promoted by Google) has excellent support for AAR dependencies. For legacy projects still using Eclipse, support for AARs is limited, but can be achieved using various plugins/workarounds. For more information on using AAR dependencies within Eclipse, please see [here](https://commonsware.com/blog/2014/07/03/consuming-aars-eclipse.html) (However, please note that this is unsupported.)

### Upgrading from SDK v4.4.0

This has been a major revision.

1. Tokens (logging in, enrolment and validation) no longer form part of the SDK
2. You no longer need to use Intents (and ActivityResults)
3. Android SDK 16-19 is NO LONGER supported. Now requires a minimum of Android SDK 21+ (v5 Lollipop).
4. Options have changed

#### Tokens

For security reasons, the old three-step flow has been separated out. Logging in, enrolment and validation are now done via our API only. The SDK now only provides the scanner function. This allows for a more secure flow. You are expected to secure your apiKey and secret on your own API servers (and no longer have to ship them inside your app) behind suitable end points. There your servers will call our API when called upon by your app.

For convenience, and certainly NOT for production, we provide [sample client api code](https://github.com/iProov/android/tree/master/maven/com/iproov/android-api-client) to help you to test your app out before you have suitable server endpoints created. Indeed, the ["Waterloo Bank" sample app](https://github.com/iProov/android/tree/master/waterloo-bank) uses this, so you can look at that for sample usage.

#### Launching

Note that if you are using Kotlin then the ["Waterloo Bank" sample app](https://github.com/iProov/android/tree/master/waterloo-bank) demonstrates both Java and Kotlin for to compare and contrast.

##### Old Method (v4.4.0)

```java
Intent i = new IProov.NativeClaim.Builder(actvity)
.setMode(IProov.Mode.Verify)
.setServiceProvider("{{api-key}}")
.setUsername("{{username}}")
.getIntent();
startActivityForResult(i, 0);
```

##### New Method (v5.0.0)

```java
IProov.Options options = new IProov.Options()
	.setAutostart(true);
	.setLogoImage(R.mipmap.ic_launcher);
	.setBoldFont("Merriweather-Bold.ttf");

IProov.getIProovConnection(actvity).launch(options, token, new IProov.IProovCaptureListener() {
    @Override public void onSuccess(String token) {    }
    @Override public void onFailure(String reason, String feedback) {    }
    @Override public void onProgressUpdate(String message, double progress) {    }
    @Override public void onError(IProovException e) {    }
    @Override public void log(String title, String message) {    }
});

```

##### Old Options (v4.4.0)

Required

+ `String baseURL;`

Optional

+ `boolean autoStart = false;`  enable it by default, and rename it to autoStartDisabled
+ `String localeOverride = "";`  rename it to simply "locale"
+ `boolean messageDisabled = false;`  remove this option, and replace with "title" which is string which can be passed in to override the message
+ `boolean pinningDisabled = false;`
+ `int[] certificateFiles;`
+ `int startingBackgroundColor;`
+ `int startingEdgeColor;`
+ `int lowLightBackgroundColor;`
+ `int lowLightEdgeColor;`
+ `boolean enableScreenshots;`
+ `boolean enableRemoteLogging;` - removed
+ `String regularFont;`
+ `String boldFont;`
+ `boolean swapMessagePosition;` - removed
+ `int connectingOvalColor;`
+ `int notReadyOvalColor;`
+ `int readyOvalColor;`
+ `int logoImage;`
+ `int notificationImage;` -- what is this?
+ `String notificationTitle;` -- what is this?
+ `String pushToken;` - removed
+ `int maxPitchAngle;`
+ `int maxYawAngle;`
+ `int maxRollAngle;`

### New Options (v5.0.0)

Required

+ `String streamingURL;` - was called baseURL

Optional

+ `boolean autoStartDisabled = true;` - was called autoStart and defaulted false
+ `String locale = "";` - was called localeOverride
+ `String title;` - replaces messageDisabled, allowing title (message) to be changed, otherwise set by system
+ `boolean pinningDisabled = false;`
+ `int[] certificateFiles;`
+ `int startingBackgroundColor;`
+ `int startingEdgeColor;`
+ `int lowLightBackgroundColor;`
+ `int lowLightEdgeColor;`
+ `boolean enableScreenshots;`
+ `String regularFont;`
+ `String boldFont;`
+ `int connectingOvalColor;`
+ `int notReadyOvalColor;`
+ `int readyOvalColor;`
+ `int logoImage;`
+ `int notificationImage;` -- what is this?
+ `String notificationTitle;` -- what is this?
+ `int maxPitchAngle;`
+ `int maxYawAngle;`
+ `int maxRollAngle;`


### Upgrading from SDK v3.4.x

NB: the UIOptions class has been renamed to IProovConfig. IProovConfig now also includes `setPrivacyPolicyDisabled`, `setInstructionsDialogDisabled` and `setMessageDisabled`, which have been moved from `NativeClaim.Builder`

### Upgrading from SDK v3.3

There are now some additional options available to customize the interface presented by the SDK. See the "Configuration Options" section of Readme for more info.

### Upgrading from SDK v3.2

In SDK v3.1.0, we moved to explicit Intents with methods to build the Intent for you. We had feedback from users that they wanted more customisation options when creating an iProov request, so we have now moved to a builder-style approach for building the intent which allows a much greater degree of flexibility.

#### Old method (v3.2):

```java
Intent i = IProov.newVerifyUsernameIntent(this, "{{api-key}}", "{{username}}");
startActivityForResult(i, 0);
```

#### New method (v3.3):

```java
Intent i = new IProov.NativeClaim.Builder(this)
.setMode(IProov.Mode.Verify)
.setServiceProvider("{{api-key}}")
.setUsername("{{username}}")
.getIntent();
startActivityForResult(i, 0);
```

Consult the documentation for the full set of builders and available options that they can accept.

### Upgrading from SDK v3.1 and earlier

Previously, iProov was launched by starting an Intent with the action `IProov.INTENT_IPROOV`. We have now moved to using explicit Intents.

We have also taken this opportunity to simplify the process of launching iProov, so we provide a series of `IProov.newIntent()` methods that builds the Intent for you, via a simple, clean API.

For further information, see the Launch Modes section. An example of the new approach versus the old one is as follows:

#### Old method (pre-v3.2):

```java
Intent i = new Intent(IProov.INTENT_IPROOV);
i.putExtra(IProov.EXTRA_MODE, IProov.Mode.Verify.ordinal());
i.putExtra(IProov.EXTRA_SERVICE_PROVIDER, "{{api-key}}");
i.putExtra(IProov.EXTRA_USERNAME, "{{username}}");
startActivityForResult(i, 0);
```

#### New method (v3.2):

```java
Intent i = IProov.newVerifyUsernameIntent(this, "{{api-key}}", "{{username}}");
startActivityForResult(i, 0);

```

The delivery of the iProov result to your Activity via `onActivityResult()` is unchanged.

### Upgrading from SDK v2.6.5 and earlier

You are no longer required to explicitly initialise iProov with a call `IProov.init(context)` before using iProov in your application, which was introduced in SDK v2.6.4.

You should remove any calls to `IProov.init(context)` from your application.