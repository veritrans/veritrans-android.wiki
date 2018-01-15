# Overview

GO-PAY is direct debit using GO-JEK account. It uses GO-JEK app to complete the payment, whether by using deeplink or QR code scan. This payment type is asynchronous.

# Implementation
We provide interface for transaction callback. You just need to implement TransactionCallback when make a transaction to get transaction response.
It contains three implemented methods `onSuccess`, `onFailure` and `onError`.

```Java
public interface TransactionCallback {
    //transaction response when success
    public void onSuccess(TransactionResponse response);

    //response when transaction failed
    public void onFailure(TransactionResponse response, String reason);

    //general error
    public void onError(Throwable error);
}
```

## Start the Payment

To start payment, use `paymentUsingGoPay ` on `MidtransSDK` instance. Please note if you want to use deeplink function of GO-JEK, you need to make sure GO-JEK app is already installed in user's device.

```Java
MidtransSDK.getInstance().paymentUsingGoPay(AUTHENTICATION_TOKEN, new TransactionCallback() {
        @Override
        public void onSuccess(TransactionResponse response) {
            //action when transaction success
        }

        @Override
        public void onFailure(TransactionResponse response, String reason) {
            //action when transaction failure
        }

        @Override
        public void onError(Throwable error) {
            //action when error
        }
    }
);
```

## Handle deeplink and / or QR code

Since this payment channel needs GO-JEK app, and GO-JEK app isn't officially supported in tablet, you may need to treat tablet users slightly different. We suggest using deeplink if payment happens in smartphone (less than 7 inch diagonal screen) and using QR code otherwise.

After successfully start the payment, you will get `TransactionResponse`. From it, you can retrieve deeplink or QR code by using this code :

```Java
String deeplinkUrl = response.getDeeplinkUrl();
String qrCodeUrl = response.getQrCodeUrl();
```

For deeplink way, put `deeplinkUrl` into your view `OnClickListener`, so whenever user tap that view, it will redirect to GO-PAY page. To implement redirection, you can use this code :

```Java
Intent intent = new Intent(Intent.ACTION_VIEW, Uri.parse(deeplinkUrl));
startActivity(intent);
```

For QR code method, simply load QR code as image using your favorite library (or your own implementation). Make sure it has decent enough size so mobile phone camera can scan it in order to complete the transaction. Please note that user should use GO-JEK app to scan the QR code.