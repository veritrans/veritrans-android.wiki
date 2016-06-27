# Overview

This payment methods require user to input token APPLI response from Mandiri.

# Implementation

## Setup Event Bus

Before doing the charging, you must setup the event bus subscriber to your calling class.

We provide interface to make this easier. You just need to implement `TransactionBusCallback` in your class.

It contains four implemented methods `onSuccess`, `onFailure` and two general callback methods

```Java
@Subscribe
@Override
public void onEvent(TransactionSuccessEvent event) {
    // Success Event
}

@Subscribe
@Override
public void onEvent(TransactionFailedEvent event) {
    // Failed Event
    String errorMessage = event.getMessage();
}
```

## Start the Payment

First, create `MandiriClickPayModel` instance.

```Java
MandiriClickPayModel mandiriClickPayModel = new MandiriClickPayModel();
mandiriClickPayModel.setCardNumber(DEBIT_CARD_NUMBER);
mandiriClickPayModel.setInput1(INPUT_1); // INPUT_1 is last 10 digit of debit card number
mandiriClickPayModel.setInput2(INPUT_2); // INPUT_2 is gross amount
mandiriClickPayModel.setInput3(INPUT_#); // INPUT_3 is random number
mandiriClickPayModel.setToken(CHALLENGE_TOKEN);
```

## Capture Transaction Information

It is provided in `TransactionSuccessEvent`.

```Java
TransactionResponse response = transactionSuccessEvent.getResponse();
```