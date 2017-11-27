

>NOTE FOR ECLIPSE USERS: The SDK is packaged in AAR format. Android Studio (which is now the main Android development environment being promoted by Google) has excellent support for AAR dependencies. For legacy projects still using Eclipse, support for AARs is limited, but can be achieved using various plugins/workarounds. For more information on using AAR dependencies within Eclipse, please see [here](https://commonsware.com/blog/2014/07/03/consuming-aars-eclipse.html) (However, please note that this is unsupported.)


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