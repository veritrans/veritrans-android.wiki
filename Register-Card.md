# Register Card

Register card is a feature to allow customer save credit card token without doing transactions.

This feature is only enabled on core SDK only.

To implement it, you can use below code.

```java
MidtransSDK.getInstance().cardRegistration(cardNumber, cvv, expiryMonth, expiryYear, new CardRegistrationCallback() {
                        @Override
                        public void onSuccess(CardRegistrationResponse response) {
                            String savedTokenId = response.getSavedTokenId();
                            String maskedCard = response.getMaskedCard();
                        }

                        @Override
                        public void onFailure(CardRegistrationResponse response, String reason) {
                            // Handle failure here
                        }

                        @Override
                        public void onError(Throwable error) {
                            // Handle error here
                        }
                    });
```

Notes: 

- Card expiry must be 4 digits year. 
- Example: 2020.