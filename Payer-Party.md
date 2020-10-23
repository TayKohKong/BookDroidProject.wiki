## Get List

### Endpoint
`*GET*` */api/v1/payer-parties/list-name*

### Response Structure
```json
{
    "status": {
        "errorCode": 0,
        "errorMessage": ""
    },
    "data": [
        {
            "id": 1,
            "name": "Creditor"
        },
        {
            "id": 2,
            "name": "Debtor"
        },
        {
            "id": 3,
            "name": "Both"
        }
    ]
}
```