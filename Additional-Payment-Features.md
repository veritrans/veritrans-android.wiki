Additional Payment Features

## Custom Field

Custom field consists of `custom_field1`, `custom_field2` and `custom_field3`.

These 3 fields will be brought at payment so it will be available at MAP and HTTP notification sent to merchant.

> Set up custom field

```java
TransactionRequest transactionRequest = MidtransSDK.getInstance().getTransactionRequest();
transactionRequest.setCustomField1(CUSTOM_FIELD_1);
transactionRequest.setCustomField2(CUSTOM_FIELD_2);
transactionRequest.setCustomField3(CUSTOM_FIELD_3);
MidtransSDK.getInstance().setTransactionRequest(transactionRequest);
```

## Pre Authorization

Pre Authorization is a feature to set credit card transaction type into `authorize`.

If the transaction type is `authorize` then merchant need to capture the payment in MAP.

To use this feature you need to add a settings into credit card options in transaction request.

> Set up authorize transaction

```java
CreditCard creditCard = new CreditCard();
creditCard.setType(CardTokenRequest.TYPE_AUTHORIZE);

// Set into transaction Request
TransactionRequest transactionRequest = MidtransSDK.getInstance().getTransactionRequest();
transactionRequest.setCreditCard(creditCard);

// Set into SDK instance
MidtransSDK.getInstance().setTransactionRequest(transactionRequest());
```

## Custom VA Number
Mobile SDK Provides a feature that allows to customize VA Number for BCA Bank transfer  and Permata Bank Transfer payment methods. The Custom VA number must consist of numbers.
To use this feature on Android SDK, you need to set your custom VA number to **TransactionRequest** object.

**Note**
- Custom VA Number for Permata Bank Transfer **must be 10 digits**

>Custom VA Number Permata Bank

```java
// ....

TransactionRequest transactionRequest = MidtransSDK.getInstance().getTransactionRequest();
// custom va number for Permata Bank Transfer must be 10 digits
String PERMATA_VA_NUMBER = "1234512345";
// Set into transaction Request
transactionRequest.setPermataVa(
        new BankTransferRequestModel(PERMATA_VA_NUMBER);
// ...

);
```

>Custom VA Number BCA Bank

```java
// ....

TransactionRequest transactionRequest = MidtransSDK.getInstance().getTransactionRequest();
// custom va number
String BCA_VA_NUMBER = "1234512345";
// Set into transaction Request
transactionRequest.setBcaVa(
        new BankTransferRequestModel(BCA_VA_NUMBER);
);
// ...

);
```
