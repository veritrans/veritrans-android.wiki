# Overview

Offers allows merchants to provide special discounts and offers to the consumers for using cards from a specific bank(also called BIN Promos)

This is available only for [Credit Card Payment](https://github.com/veritrans/veritrans-android/wiki/Credit-Card-Payment-Usage). 

There can be 2 types of offers.

* Normal offers: eg. offering a 35% discount if the Credit card is from Mandiri
* Installments: Provide installment schemes if the card is master card

Merchants can implement the callback with the response similar to the following JSON

```JSON
 {
  "status_code": 200,
  "status_message": "success",
  "data": {
    "discount": [
      {
        "title": "Mandiri Heboh Hura Hura",
        "description": "Diskon 35% bagi pengguna Mandiri dan pengguna dengan CC berawalan 48111",
        "discount_percentage": 35,
        "bins": [
          "mandiri",
          "48111"
        ]
      },
      {
        "title": "BNI Wow Banget",
        "description": "Diskon 20% bagi pengguna kartu kredit BNI",
        "discount_percentage": 20,
        "bins": [
          "bni"
        ]
      }
    ],
    "installment": [
      {
        "title": "Cicilan Mandiri dan BNI 6 dan 12 Bulan",
        "description": "Cicilan 0% bagi pengguna Mandiri dan BNI selama 6 atau 12 Bulan",
        "installment_terms": [
          "6",
          "12"
        ],
        "bins": [
          "mandiri",
          "bni"
        ]
      },
      {
        "title": "Cicilan Mandiri dan BNI 6 Bulan",
        "description": "Cicilan 0% bagi pengguna kartu kredit berawalan 5410111 selama 6 Bulan",
        "installment_terms": [
          "6"
        ],
        "bins": [
          "5410111"
        ]
      }
    ]
  }
}
```

We can validate offers with comparing bin numbers with first characters of credit card.

If card number matches then offer valid for given card number.

# Implementation

## Event Bus Setup

See: [Setup Event Bus](https://github.com/veritrans/veritrans-android/wiki/Core-Flow#setup-event-bus).

Implement `GetOfferBusCallback` interface and add `@Subscribe` annotation for each implemented methods.

```Java
@Subscribe
@Override
public void onEvent(GetOfferSuccessEvent event) {
    //Success implementation
    GetOffersResponseModel response = event.getResponse();
    // Get bin promo
    ArrayList<OfferListModel> bins = getOffersResponseModel.getOffers().getBinpromo();
    // Get installment promo
    ArrayList<OfferListModel> installments = getOffersResponseModel.getOffers().getInstallments();
}

@Subscribe
@Override
public void onEvent(GetOfferFailedEvent event) {
    //Failed implementation
    String errorMessage = event.getMessage();
}

//There are two more onEvent methods which handles generic error and unavailable network error.
```

## Start the get offer list 

This will start the get offer list proccess.

```
veritransSDK.getOffersList();
```
## Doing the payment

The flow will be same as standard credit card transaction.

The only difference will be the parameters when doing the tokenize or charging.

### Set the bin parameters 

Bins parameters that you got in `GetOfferSuccessEvent` can be set in `CardTokenRequest` object.

```Java
cardTokenRequest.setBinsArray(bins.get(SELECTED_OFFER_POSITION).getBins());
```

### Set the installment parameters

Installment parameters that you got in `GetOfferSuccessEvent` can be set in `CardTokenRequest` object.

```Java
cardTokenRequest.setInstalment(true); 
cardTokenRequest.setInstalmentTerm(Integer.Parse(installments.get(OFFER_SELECTED_POSITION).getDuration(SELECTED_DURATION_POSITION))); 
```