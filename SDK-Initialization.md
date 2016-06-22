# Overview 

Instantiate sdk after application finishes launching processes. This can be done on Application class or your Main Activity class then call it at `onCreate` method.

## Coreflow Initialization
coreflow sdk initialization is done by implement the SdkCoreFlowBuilder
```Java
// SDK coreflow initialization process
            VeritransSDK veritransSDK = new SdkCoreFlowBuilder(this, CLIENT_KEY, BASE_URL)
                    .enableLog(true)
                    .setDefaultText("open_sans_regular.ttf") 
                    .setSemiBoldText("open_sans_semibold.ttf")
                    .setBoldText("open_sans_bold.ttf")
                    .setMerchantName("mechantName")
                    .buildSDK();
```

Or if you have defined the client key and in your `build.gradle` script just like [previous guide](https://github.com/veritrans/veritrans-android/wiki/SDK-Installation#product-flavor-definition-optional)

```Java
            VeritransSDK veritransSDK = new SdkCoreFlowBuilder(this, BuildConfig.CLIENT_KEY, BuildConfig.BASE_URL)
                    .enableLog(true)
                    .setDefaultText("open_sans_regular.ttf")
                    .setSemiBoldText("open_sans_semibold.ttf")
                    .setBoldText("open_sans_bold.ttf")
                    .setMerchantName("mechantName")
                    .buildSDK();
```
- CONTEXT - Application context.
- CLIENT_KEY - Provided by MAP
- BASE_URL - Merchant server Base URL

## UIFlow Initialization
UIflow sdk initialization is done by implement the SdkUIFlowBuilder class
```Java
// SDK uiflow initialization process
            VeritransSDK veritransSDK = new SdkUIFlowBuilder(CONTEXT, CLIENT_KEY, BASE_URL)
                    .setUIFlow(new UIFlow())// initation uiflow mode
                    .setExternalScanner(new ScanCard())
                    .enableLog(true)
                    .setDefaultText("open_sans_regular.ttf")
                    .setSemiBoldText("open_sans_semibold.ttf")
                    .setBoldText("open_sans_bold.ttf")
                    .setMerchantName("merchantName")
                    .buildSDK();
```

Or if you have defined the client key and in your `build.gradle` script just like [previous guide](https://github.com/veritrans/veritrans-android/wiki/SDK-Installation#product-flavor-definition-optional)

```Java
            VeritransSDK veritransSDK = new SdkUIFlowBuilder(CONTEXT, BuildConfig.CLIENT_KEY, BuildConfig.BASE_URL)
                    .setUIFlow(new UIFlow())// initialization for uiflow mode
                    .setExternalScanner(new ScanCard()) //initialization for external scancard
                    .enableLog(true)
                    .setDefaultText("open_sans_regular.ttf") 
                    .setSemiBoldText("open_sans_semibold.ttf")
                    .setBoldText("open_sans_bold.ttf")
                    .setMerchantName("merchantName")
                    .buildSDK();
```
- CONTEXT - Application context.
- CLIENT_KEY - Provided by MAP
- BASE_URL - Merchant server Base URL

Instance of Veritrans SDK is singleton.

The SDK instance is accessible via

```Java
VeritransSDK.getVeritransSDK();
```

In order to perform transactions set appropriate details to it using various setter methods, invoke payment method to perform transaction. You can perform only one transaction at a time.