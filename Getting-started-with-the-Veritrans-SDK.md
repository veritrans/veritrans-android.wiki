Veritrans SDK is a library that simplifies the process of making transactions on [Veritrans Payment gateway](https://veritrans.co.id).

### Transaction Flow

> There are three parties involved in the payment process for making a payment:

> 1. Merchant Server Backen (Implemented by the app author)
> 2. Customers (Who are making the payment on their mobile devices)
> 3. Veritrans(Payment Processor)

> Steps in a mobile transaction

> 1. **Click Pay**: Customers enter credit card details on your mobile application, and press the butt
on `PAY` to complete the payment.

> 2. **Sending data**: When customers press the button `PAY`, our mobile SDK will incorporate sensitive credit card information with a key client. The combined data is sent to the Veritrans server that is exchanged into *onetime-token* ( "token").

> 3. **Getting Token**: Veritrans Token will return the application to customers android phone. Token will be valid for **3 minutes** at a regular credit card transactions and **10 minutes** if the feature is 3D Secure is used. Token cannot be used again if the expired time was passed.


> 4. **Sending Token**: Then Token is sent to merchant server. Please note, merchant will only receive a token in as the exchange for credit card details. **Merchant should not store or process information from credit cards**. This ensures that the merchant is PCI-DSS compliant.

> 5. **Request Charge**: Merchant server requests a charge transaction to Veritrans using Token plus some other information (example: customer details, product details, address).


> 6. **Transaction Response Handling**: Veritrans returns the response status of the transaction, such as: Capture, Settlement

> 7. **Transaction information**: Merchant tells the transaction results to customers, ie.The purchase is confirmed.

![Transaction Flow Figure](![Transaction Flow Figure](https://dl.dropboxusercontent.com/u/16784960/graphic%20assets-1.jpg "Transaction Flow Figure")



### Payment types Supported
1. Credit/Debit Cards - Support for making payments via credit cards and or debit cards using our `two-clicks` feature. We support `Visa`, `Mastercard`, `American Express` and `JCB`
2. [Mandiri ClickPay](http://www.bankmandiri.co.id/article/faq-ib.aspx)
3. [CIMB Clicks](https://www.cimbclicks.co.id/)
4. [ePay BRI](http://e-pay.bri.co.id/)
5. [Indosat Dompetku](https://plus.dompetku.com/)
6. [Mandiri e-Cash](http://mandiriecash.co.id/home/)
7. Bank Transfer - Support payment using Permata Virtual Account and BCA Virtual Account.
8. [Mandiri Bill Payment](http://www.bankmandiri.co.id/article/BillPayment.asp)
9. Indomaret - Payment via convenience Stores
10. [BCA Klikpay](https://klikpay.klikbca.com/)
11. [KlikBCA](http://www.klikbca.com/)
12. Kiosan

### Other features
1. Offers - supports offers like BIN Promos, Discounts , Installments,  etc.
2. Register Card : Securely store the credit card tokens with the merchants for seamless payment experience


### Supported Modes

1. *UI flow* (Recommended) : We provide the drop in User interface for making transactions on all the payment types supported by Veritrans. Watch the [video](https://www.youtube.com/watch?v=EefsTMXCscg) for the default UI flow example.
2. *Core flow* : We provide an API only implementation for all payment types, This allows users to `Bring your own UI` to the mobile App.

### Prerequisites

1. Please familiarize yourself with our [documentation](http://docs.veritrans.co.id/en/welcome/index.html)
2. Create a merchant account in [MAP](https://my.veritrans.co.id)
3. Setup your merchant accounts settings, in particular Notification URL.
4. Checkout the [Veritrans SDK Demo App](https://github.com/veritrans/veritrans-android-example) and walk through the implementation.
5. Checkout the [Veritrans Merchant server Reference Implementation](https://github.com/veritrans/mobile-merchant-server), and walk through the API's that you may need to implement on your backend server.

### Security Aspects

* There are 2 seperate keys *CLIENT_KEY* and *SERVER_KEY* (available on [MAP](https://my.veritrans.co.id))
  * CLIENT_KEY is used for tokenizing the credit card. It can only be used from the Client(mobile device)
  * SERVER_KEY is used for acquiring the token from the Veritrans server. It is *not* to be used from the device, all API requests that use the SERVER_KEY need to be made from the Merchant Server.
* We use strong encryption for making connections to Merchant server, please make sure it has valid https Certificate.
* Please be careful logging payment related information to the logs(especialy when using Core flow).


Following are  configurable parameters of sdk that can be used while performing transaction -

1. Merchant server Endpoint- url of server to which transaction data will be sent. This will also be referred to as a merchant server
2. Transaction details - contains payment information like amount, order Id, payment method etc.
3. Veritrans Client Key - token that specified by merchant server to enable the transaction using `credit card`. Available on the [MAP](https://my.veritrans.co.id)
