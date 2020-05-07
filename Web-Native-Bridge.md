## Introduction

[iProov's Web SDK](https://github.com/iProov/web) provides a feature-complete implementation of iProov, developed purely in web technologies and runs in all modern browsers.

We now provide a **Web/Native bridge** which will seamlessly launch the native Android SDK from your WebView-based app, iProov the user, and then transparently deliver the callbacks to your WebView-based app.  

This has been designed to require minimal implementation changes to your app, by translating the native callbacks into JavaScript events.

We have also implemented this in such a way that if your webpages are served both in-app (via a WebView) and also via a conventional browser, users can iProov either via the Web SDK or native SDK, depending on whether camera acccess is supported.

## Implementation (web)

1. You need to integrate the iProov Web SDK into your app's webpage(s). Follow the integration instructions [here](https://github.com/iProov/web#-installation).

	> TIP: Once the iProov Web SDK has been integrated, test it is working properly in a conventional browser (e.g. Mobile Safari) before proceeding.

2. You need to make sure you set the `prefer_app` attribute on your `<iproov-me>` element, so that the Web SDK will attempt to launch the native SDK when the launch button is pressed. You should either set it to `"always"` (for pages that are only ever accessed via a WebView), or `"android-webview"` (if the pages are served both via WebViews and via traditional browsers).

## Implementation (app)

1. Include the iProov Android SDK v5.2.0+ into your native app. Follow the installation instructions [here](https://github.com/iProov/android#-installation).

	>  NOTE: You only need to follow the "Installation" instructions, not "Get Started".
	

2. Enable JavaScript execution in your webView

	```kotlin
	webView.settings.javaScriptEnabled = true
	```

4. You need to pass webView navigation events to the iProov SDK so that it will be launched when requested by the Web SDK, you do this by attaching a `WebViewClient`:

##### Kotlin

```kotlin
	override fun onCreate(savedInstanceState: Bundle?) {
            super.onCreate(savedInstanceState)

	    val webView : WebView = findViewById(R.id.your_webView)
            webView.webViewClient = object : WebViewClient() {

            @RequiresApi(Build.VERSION_CODES.LOLLIPOP)
            override fun shouldOverrideUrlLoading(view: WebView?, request: WebResourceRequest?): Boolean
                = request?.let { IProov.handle(it.url, view!!) } ?: false

            override fun shouldOverrideUrlLoading(view: WebView?, url: String?): Boolean
                = url?.let { IProov.handle(Uri.parse(it), view!!) } ?: false
        }
    }
```
##### Java


```java
    @Override
    protected void onCreate(@Nullable Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        WebView webView = findViewById(R.id.your_webView);

        webView.setWebViewClient(new WebViewClient() {

            @RequiresApi(api = Build.VERSION_CODES.LOLLIPOP)
            @Override
            public boolean shouldOverrideUrlLoading(WebView view, WebResourceRequest request) {
                return IProov.handle(request.getUrl(), view);
            }

            @Override
            public boolean shouldOverrideUrlLoading(WebView view, String url) {
                return IProov.handle(Uri.parse(url), view);
            }
        });
    }
```
	
	> Note: The `IProov.handle()` call is only ever used to determine whether to launch the native SDK in response to the navigation event, and this is done locally on-device. iProov does not monitor or collect the navigation events in your app. If you are concerned about this call from a privacy perspective, you can feel free to add an additional check to only pass iProov URL's with the host `iproov.app`.
	
🎉 **Congratulations!** You have now successfully integrated the Web/Native bridge. You can now try launching the iProov Web SDK from within your WebView-based app. You should find that the native SDK is launched, and then delivers the callbacks straight back to the 