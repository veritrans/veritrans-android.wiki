# Core Flow Implementation Guide

## Installation

Add midtrans bintray repository in your `build.gradle`.

*Sandbox Dependencies*

```Groovy
compile 'com.midtrans.corekit:$VERSION-SANDBOX'
```

*Production Dependencies*

```Groovy
compile 'com.midtrans.corekit:$VERSION'
```

## Initialise SDK

This can be implemented in application or your main activity class.

```Java
SdkCoreFlowBuilder.init(CONTEXT, CLIENT_KEY, BASE_URL)
    .enableLog(true)
    .buildSDK();
```

Note:

- `CONTEXT` is application or activity context
- `CLIENT_KEY` is Veritrans Client Key (from MAP)
- `BASE_URL` is merchant server URL. 
	- For merchant server implementation please see [this page](https://github.com/veritrans/veritrans-android/wiki/Implementation-for-Merchant-Server).

To get SDK instance you can use this:

```Java
MidtransSDK midtransSDK = MidtransSDK.getInstance();
```

## Initialise Transaction Request

Before using this SDK to pay, you must set the transaction request into SDK instance.

### Transaction Details (Required)

`TRANSACTION_ID` and `TOTAL_AMOUNT` was required to create a transaction request.

```Java
TransactionRequest transactionRequest = new TransactionRequest(TRANSACTION_ID, TOTAL_AMOUNT);
```

### Customer Details (Optional)

Customer Details was optional when creating transaction request.

```Java
CustomerDetails customer = new CustomerDetails(FIRST_NAME, LAST_NAME, EMAIL, PHONE_NUMBER);

transactionRequest.setCustomerDetails(customer);
```
Note: This was assumed that you have created `transactionRequest` object using required parameters.

### Item Details (Optional)

ItemDetails class holds information about item purchased by user. TransactionRequest takes an array list of item details. 

```Java
ItemDetails itemDetails1 = new ItemDetails(ITEM_ID_1, ITEM_PRICE_1, ITEM_QUANTITY_1, ITEM_NAME_1);
ItemDetails itemDetails2 = new ItemDetails(ITEM_ID_2, ITEM_PRICE_2, ITEM_QUANTITY_2, ITEM_NAME_2);

// Create array list and add above item details in it and then set it to transaction request.
ArrayList<ItemDetails> itemDetailsList = new ArrayList<>();
itemDetailsList.add(itemDetails1);
itemDetailsList.add(itemdetails2);

// Set item details into the transaction request.
transactionRequest.setItemDetails(itemDetailsList);
```

Note: This was assumed that you have created `transactionRequest` object using required parameters.

### Billing Address (Optional)

BillingAddress class holds information about billing. TransactionRequest takes an array list of billing details.

```Java
BillingAddress billingAddress1 = new BillingAddress(FIRST_NAME_1, LAST_NAME_1, ADDRESS_1, CITY_1, POSTAL_CODE_1, PHONE_NUMBER_1, COUNTRY_CODE_1);

BillingAddress billingAddress2 =new BillingAddress(FIRST_NAME_2, LAST_NAME_2, ADDRESS_2, CITY_2, POSTAL_CODE_2, PHONE_NUMBER_2, COUNTRY_CODE_2);

// Create array list and add above billing details in it and then set it to transaction request.
ArrayList<BillingAddress> billingAddressList = new ArrayList<>();
billingAddressList.add(billingAddress1);
billingAddressList.add(billingAddress2);

// Set billing address list into transaction request
transactionRequest.setBillingAddressArrayList(billingAddressList);
```

Note: This was assumed that you have created `transactionRequest` object using required parameters.

### Shipping Address (Optional)

ShippingAddress class holds information about shipping address. TransactionRequest takes an array list of shipping details.

```Java
ShippingAddress shippingAddress1 = new ShippingAddress(FIRST_NAME_1, LAST_NAME_1, ADDRESS_1, CITY_1, POSTAL_CODE_1, PHONE_NUMBER_1, COUNTRY_CODE_1);

ShippingAddress shippingAddress2 =new ShippingAddress(FIRST_NAME_2, LAST_NAME_2, ADDRESS_2, CITY_2, POSTAL_CODE_2, PHONE_NUMBER_2, COUNTRY_CODE_2);

// Create array list and add above shipping details in it and then set it to transaction request.
ArrayList<BillingAddress> shippingAddressList = new ArrayList<>();
shippingAddressList.add(shippingAddress1);
shippingAddressList.add(shippingAddress1);

// Set shipping address list into transaction request.
transactionRequest.setShippingAddressArrayList(shippingAddressList);
```

### Bill Info (Optional) 

BillInfoModel class holds information about billing information that will be shown at billing details.

```Java
BillInfoModel billInfoModel = new BillInfoModel(BILL_INFO_KEY, BILL_INFO_VALUE);
// Set the bill info on transaction details
transactionRequest.setBillInfoModel(billInfoModel);
```

## Set Transaction Request into SDK Instance

After creating transaction request, you must set it into SDK instance.

```
MidtransSDK.getInstance().setTransactionRequest(transactionRequest);
```

Note: `transactionRequest` is `TransactionRequest` object created in previous step.

## Checkout Transaction

This is starting point when doing a payment. Basically, you just need to call `checkout` from SDK instance and pass a `CheckoutCallback` parameter.

```Java
MidtransSDK.getInstance().checkout(new CheckoutCallback() {
    @Override
    public void onSuccess(Token token) {
    	// Checkout token will be used to charge the transaction later
    	String checkoutToken = token.getTokenId();
    	// Action when succeded
    }

    @Override
    public void onFailure(Token token, String reason) {
	    // Action when failed
    }

    @Override
    public void onError(Throwable error) {
	    // Action when error
    }
});
```

## Get Enabled Transaction

After done the checkout, you can get Transaction details including enabled transaction options by using `getTransactionOptions` from SDK instance.

This transaction options will be helpful if you're using custom UI to show all enabled payments from MAP.

```Java
MidtransSDK.getInstance().getTransactionOptions(tokenId, new TransactionOptionsCallback() {
	@Override
	public void onSuccess(Transaction transaction) {
		// List of enabled payment method string
		List<String> enabledMethods = transaction.getTransactionData().getEnabledPayments();
	}

	@Override
   public void onFailure(Transaction transaction, String reason) {
   }

	@Override
   public void onError(Throwable error) {
   }
});
```

Table of payment codes returned from `getTransactionOptions`

| Payment Code     | Payment Name           |
| ---------------- | ---------------------- |
| credit_card      | Credit Card            |
| permata_va       | Bank Transfer Permata  |
| bca_va           | Bank Transfer BCA      |
| all_va           | Bank Transfer All Bank |
| echannel         | Mandiri Bill           |
| bca_klikpay      | BCA Klikpay            |
| bca_klikbca      | KlikBCA                |
| mandiri_clickpay | Mandiri Clickpay       |
| mandiri_ecash    | Mandiri E-Cash         |
| bri_epay         | BRI E-Pay              |
| cimb_clicks      | CIMB Clicks            |
| telkomsel_cash   | Telkomsel Cash         |
| indosat_dompetku | Indosat Dompet         |
| xl_tunai         | XL Tunai               |
| cstore           | Indomaret              |
| kioson           | Kioson                 |

## Charge Transaction

To charge a transaction, you need a checkout token to identify which transaction will be paid and payment parameters that is unique to each payment methods.

Please see the charge implementation by each method below.

- [Credit Card](https://github.com/veritrans/veritrans-android/wiki/Credit-Card-Payment-Usage)
	- [Save Card](https://github.com/veritrans/veritrans-android/wiki/Register-Credit-Card-Usage)
- [Bank Transfer](https://github.com/veritrans/veritrans-android/wiki/Bank-Transfer-Payment-Usage)
- [KlikBCA](https://github.com/veritrans/veritrans-android/wiki/KlikBCA-Payment-Usage)
- [BCA Klikpay](https://github.com/veritrans/veritrans-android/wiki/BCA-Klikpay-Payment-Usage)
- [Mandiri Clickpay](https://github.com/veritrans/veritrans-android/wiki/Mandiri-Clickpay-Payment-Usage)
- [Mandiri E-Cash](https://github.com/veritrans/veritrans-android/wiki/Mandiri-E-Cash-Payment-Usage)
- [Mandiri Billpay](https://github.com/veritrans/veritrans-android/wiki/Mandiri-Bill-Payment-Usage)
- [Epay BRI](https://github.com/veritrans/veritrans-android/wiki/Epay-BRI-Payment-Usage)
- [CIMB Clicks](https://github.com/veritrans/veritrans-android/wiki/CIMB-Clicks-Payment-Usage)
- [Indosat Dompetku](https://github.com/veritrans/veritrans-android/wiki/Indosat-Dompetku-Payment-Usage)
- [Telkomsel Cash](https://github.com/veritrans/veritrans-android/wiki/Telkomsel-Cash-Payment-Usage)
- [Indomaret](https://github.com/veritrans/veritrans-android/wiki/Indomaret-Payment-Usage)
- [Kiosan](https://github.com/veritrans/veritrans-android/wiki/Kiosan-Payment-Usage)