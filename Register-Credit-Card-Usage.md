# Overview

Veritrans provides a feature to save credit card information (wrapped as token) that can be used later for seamless payment experience.

This token can be saved on merchant server to be used later.

# Implementation

## Event Bus Setup

Before doing the card registration, you must setup the event bus subscriber to your calling class.

We provide interface to make this easier. You just need to implement `CardRegistrationBusCallback` in your class.

It contains four implemented methods onSuccess, onFailure and two general callback methods.

```Java
@Subscribe
@Override
public void onEvent(CardRegistrationSuccessEvent cardRegistrationSuccessEvent) {
    // Handle card registration success
}

@Subscribe
@Override
public void onEvent(CardRegistrationFailedEvent cardRegistrationFailedEvent) {
    // Handle card registration failed
    }
```

## Start Card Registration

Just call `cardRegistration` function on `VeritransSDK` instance using these parameters (All of these are string).

- Card Number 
- CVV Number
- Expiry Date Month (MM)
- Expiry Date Year (YYYY)

```Java
veritransSDK.cardRegistration(CARD_NUMBER, CVV_NUMBEER, EXPIRY_MONTH, EXPIRY_YEAR);
```

## Capture the response

If the registration was success, you can get the response using the `CardRegistrationSuccessEvent` object.

```Java
CardRegistrationResponse response = cardRegistrationSuccessEvent.getResponse();
// Get the token
String token = response.getToken();
// Get the masked card
String maskedCard = response.getMaskedCard();
```

# Save token on Merchant Server (Optional)

This SDK already has an implementation to save the token you got on previous implementation to merchant server (if you already have it). 

## Event Bus Setup

Before doing the card registration, you must setup the event bus subscriber to your calling class.

We provide interface to make this easier. You just need to implement `SaveCardBusCallback` in your class.

It contains four implemented methods onSuccess, onFailure and two general callback methods.

```Java
@Subscribe
@Override
public void onEvent(SaveCardSuccessEvent saveCardSuccessEvent) {
    // Handle save card success
}

@Subscribe
@Override
public void onEvent(SaveCardFailedEvent saveCardFailedEvent) {
    // Handle save card failed
}
```

## Creating `SaveCardRequest` Object

You must create a `SaveCardRequest` object before starting the save process.

You can use token and masked card from card registration response.

```Java
SaveCardRequest request = new SaveCardRequest();
request.setCode(cardRegistrationSuccessEvent.getResponse().getStatusCode());
request.setSavedTokenId(cardRegistrationSuccessEvent.getResponse().getSavedTokenId());
request.setMaskedCard(cardRegistrationSuccessEvent.getResponse().getMaskedCard());
request.setTransactionId(cardRegistrationSuccessEvent.getResponse().getTransactionId());
```

## Start Saving to Merchant Server

To start the save process, use this code 

```Java
veritransSDK.saveCards(request);
```