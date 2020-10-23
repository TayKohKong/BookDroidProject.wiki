## Get List

### Endpoint
`*GET*` */api/v1/operation-types*

### Response Structure
```json
{
    "status": {
        "errorCode": 0,
        "errorMessage": ""
    },
    "data": [
        {
            "name": "payment",
            "id": 1,
            "code": "OT001"
        },
        {
            "name": "rejected",
            "id": 2,
            "code": "OT002"
        }
    ]
}
```