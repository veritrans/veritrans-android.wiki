# Overview

We publish our SDK to [bintray repository](www.bintray.com). Please add bintray in your repository list(as below)

## Gradle Setup
### CoreFlow SDK Installation
Add one of SDK codeflow installation following into your _build.gradle_

```groovy
dependencies {
    // For using the Veritrans Sandbox
    compile 'id.co.veritrans:coreflow:0.10.10-SANDBOX'
    // For using the Veritrans Production
    compile 'id.co.veritrans:coreflow:0.10.10'
}
```

### UIFlow SDK Installation
Add one of SDK uiflow installation following into your _build.gradle_

```groovy
dependencies {
    // For using the Veritrans Sandbox
    compile 'id.co.veritrans:uiflow:0.10.10-SANDBOX'
    // For using the Veritrans Production
    compile 'id.co.veritrans:uiflow:0.10.10'
}
```

### Adding external card scanner (Using Card.io library)

We provide a plugin to integrate card.io for allowing customers to read the credit card/debit card information using the mobile phone camera.

You can add external card scanner using `ScanCardLibrary` implementation by following these steps.

#### Setup `ScanCardLibrary` in `build.gradle`.

Add this code block into your `build.gradle`.

```groovy
  //..other dependencies
   compile ('id.co.veritrans:scancard:0.10.10'){
      exclude module:'uiflow'
   }
```

#### Add `ExternalScanner` into your SDK initialization.
this external scanner can be used by following [initialization guide](https://github.com/veritrans/veritrans-android/wiki/SDK-Initialization#uiflow-initialization)

**Note**: The external scanner button will only be shown on Credit Card form if you set the external scanner.
It is also only available in the UI flow mode.

if you are using UIFlow, you can use the credit/debit card scanner SDK we have provided, by following

Following bintray repository needs to be added to your repository section in _build.gradle_

```groovy
repositories {
    jcenter()
        // Add the midtrans repository into the list of repositories
        maven { url "http://dl.bintray.com/pt-midtrans/maven" }
    }
```

## Product Flavor Definition (Optional)

Add the Merchant server URL and the Veritrans client Key in the configuration into your _build.gradle_ file 

(Note: We have different CLIENT_KEY values for *sandbox* and *production* so it's better if you have two flavors in `build.gradle` script and define them here.)

```groovy
productFlavors {
        development {
            buildConfigField "String", "BASE_URL", <MERCHANT_BASE_URL_SANDBOX>
            buildConfigField "String", "CLIENT_KEY", <MERCHANT_CLIENT_KEY_SANDBOX>
        }
        production {
            buildConfigField "String", "BASE_URL", <MERCHANT_BASE_URL_PRODUCTION>
            buildConfigField "String", "CLIENT_KEY", <MERCHANT_CLIENT_KEY_PRODUCTION>
        }
}
```

## Modify Manifest (Optional)

This can be skipped since gradle build will automatically add these permissions.

```xml
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
```


## Setup Proguard Rules

Merchants don't need to add any proguard rules to their app. This SDK will automatically add the rules when merchant enable the proguard build.
