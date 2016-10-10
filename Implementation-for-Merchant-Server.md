
### The Merchant server

Merchants need to implement the following web services for SDK to work correctly.
Note all the below take and accept Content-Type `JSON`

```
Content-Type: application/json
Accept: application/json
```

#### Mandatory

Create Token(Checkout) : This API proxies the request to [Snap Backend](https://snap-docs.veritrans.co.id/#backend-integration). This process generates the token necessary for the secure communication between Mobile SDK and Veritrans


#### Optional
We also additionaly call a few Web services if 1-Click or 2-Clicks is enabled (UI Flow Only):

* To Store Credit Card Tokens: We explicitly invoke `POST` on `/card/<userid>/tokens` to allow the backend store generated credit card token after a successful Credit card charge
* To Retrive Credit card Tokens : We explicitly invoke `GET` `GET /users/{user_id}/tokens` to retrive 

The *UserId* refers to a unique id generated for the user on the mobile device.

##### Store Credit Card Token

`POST` on `/card/<userid>/tokens` 

 Request Body.
```JSON
{
    "status_code": "200",
    "masked_card": "481111-1114",
    "saved_token_id": "481111ROMUdhBGMQhjVtEPNcsGee1114",
}
```
Response 
```JSON
{
    "status_code": 201,
    "status_message": "Card is saved"
}
```

##### List Credit Cards

`GET` on `/card/<userid>/tokens` 

Request Body
None

 Response Body.
```JSON
{
    "status_code": 200,
    "status_message": "success",
    "data": [
        {
            "saved_token_id": "481111ROMUdhBGMQhjVtEPNcsGee1114",
            "masked_card": "481111-1114"
        }
    ]
}
```
