This is the technical writing portfolio of Kartik Nayak.

# Sample API Documentation
##  Introduction
-> What is a Stripe; What's this API all about; Use this API for finance management services for the storage.
## How to connect to the Stripe API;  
... To connect to the Stripe API, you need to use the https://stripe.com base URL.
You also need to register your account on Stripe.com to get access to the full URL page.

## How to Authenticate to the Stripe API; Follow the below steps for validation:
-> Go to the Stripe URL page and click on the Authentication tab.
-> Stripe API documentation supports the following Authentication:
-> Bearer token...
---Find the example below:
authenticate via bearer auth (e.g., for a cross-origin request), use -H "Authorization: Bearer sk_test_4eC39HqLyjWDarjtT1zdp7dc" instead of -u sk_test_4eC39HqLyjWDarjtT1zdp7dc.

## Requests and Response of Stripe API; 
-> All requests and responses must be made over [HTTPS](http://en.wikipedia.org/wiki/HTTP_Secure). Calls made over plain HTTP will fail. API requests without authentication will also fail.

200 Ok...400 bad request

## Functionality
What can one do using the Stripe API;
-> As a developer you can:
* Check the balance on your credit card

### Balance
You can use the balance request to find out what is the amount available on your credit card.

`Get` operation is possible only for this request:
End-point for this operation:
`{{baseUrl}}/v1/balance`

#### Responses:
Responses will return standard codes:

Response Code `200: OK`

{
    "object": "balance",
    "available": [
        {
            "amount": 0,
            "currency": "inr",
            "source_types": {
                "card": 0
            }
        }
    ],
    "livemode": false,
    "pending": [
        {
            "amount": 0,
            "currency": "inr",
            "source_types": {
                "card": 0
            }
        }
    ]
}

#### Parameters:
`Parameter1` - This is when you should use it; optional/mandatory; do we have prefix values; for example ...


