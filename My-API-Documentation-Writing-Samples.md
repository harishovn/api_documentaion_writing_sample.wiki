Welcome to the api_documentaion_writing_sample wiki!
Stripe API supports the following types of authetication:


Authentication: Bearer

## Requests and Responses of the Stripe API

## Functionality
give a summary about the heading function

As a developer using the Stripe API you can:
- Check the balance on a credit card 

### Balance
You can use the balance request to find out what's the amount available in a credit card.

GET operation is possible only for this request!<br>
End point for this operation:<br> 
`{{baseUrl}}/v1/balance`

Response Code:<br>
**200 OK**<br>
`{<br>
    "object": "balance",<br>
    "available": [<br>
        {<br>
            "amount": 0,<br>
            "currency": "inr",<br>
            "source_types": {<br>
                "card": 0<br>
            }<br>
        }<br>
    ],<br>
    "livemode": false,<br>
    "pending": [<br>
        {<br>
            "amount": 0,<br>
            "currency": "inr",<br>
            "source_types": {<br>
                "card": 0<br>
            }<br>
        }<br>
    ]<br>
}`