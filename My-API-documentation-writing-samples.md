This is the technical writing portfolio of Gokulnath

# Introduction
Stripe API helps to perform various transactions online. It provides seamless services to connect to the relevant features at any give time.

# How to connect to the Stripe API?
Follow the below procedure to connect with Stripe APIs:

# How to authenticate to the Stipe API?
Follow the below steps to authenticate required Stripe APIs.

# Requests and Responses of the Stripe API
 Mention all the requests that can be used with this API and the various responses you are expected to get for them.

## Functionalities
### Balance check
You can check yours account balance through bank's mobile app, net banking, UPI apps, etc. In every mode, the apt API's are triggered for effective usage.

`GET` operation is possible for this request.
Endpoint for the operation is `{{baseUrl}}/v1/balance`.

Responses return standard codes.

Response code: 200 OK

{
    "object": "balance",
    "available": [
        {
            "amount": 0,
            "currency": "usd",
            "source_types": {
                "card": 0
            }
        }
    ],
    "livemode": false,
    "pending": [
        {
            "amount": 0,
            "currency": "usd",
            "source_types": {
                "card": 0
            }
        }
    ],
    "refund_and_dispute_prefunding": {
        "available": [
            {
                "amount": 0,
                "currency": "usd"
            }
        ],
        "pending": [
            {
                "amount": 0,
                "currency": "usd"
            }
        ]
    }
}