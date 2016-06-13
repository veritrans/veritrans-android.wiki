# Overview 

Instantiate sdk after application finishes launching processes. This can be done on Application class or your Main Activity class then call it at `onCreate` method.

```Java
// SDK initialization process
VeritransBuilder veritransBuilder = new VeritransBuilder(context, VT_CLIENT_KEY, BASE_URL_MERCHANT);
veritransBuilder.enableLog(true);   // enable logs for debugging purpose.
veritransBuilder.setMerchantName(MERCHANT_NAME); // set merchant name
veritransBuilder.buildSDK();
```

Or if you have defined the client key and in your `build.gradle` script just like [previous guide](https://github.com/veritrans/veritrans-android/wiki/SDK-Installation#product-flavor-definition-optional)

```Java
VeritransBuilder veritransBuilder = new VeritransBuilder(CONTEXT, BuildConfig.CLIENT_KEY, BuildConfig.BASE_URL);
veritransBuilder.enableLog(true);   // enable logs for debugging purpose.
veritransBuilder.setMerchantName(MERCHANT_NAME); // set merchant name
veritransBuilder.buildSDK();

- CONTEXT - Application context.
- CLIENT_KEY - Provided by MAP
- BASE_URL - Merchant server Base URL
```

Instance of Veritrans SDK is singleton.

The SDK instance is accessible via

```Java
VeritransSDK.getVeritransSDK();
```

In order to perform transactions set appropriate details to it using various setter methods, invoke payment method to perform transaction. You can perform only one transaction at a time.