## Get Detail by Id

### Endpoint
`*GET*` */api/v1/operations/{operationId}*

### Path Variable
operationId*: Long

### Response Structure
```json
{
    "status": {
        "errorCode": 0,
        "errorMessage": ""
    },
    "data": {
        "id": 1,
        "code": "OT001",
        "name": "Check Payment",
        "fees": [
            {
                "currency": {
                    "id": 2,
                    "code": "KHR",
                    "name": "Khmer Riel"
                },
                "min": 1000,
                "max": 10000,
                "fee": 400,
                "sdrCode": "101000"
            },
            {
                "currency": {
                    "id": 1,
                    "code": "WON",
                    "name": "Korean Won"
                },
                "min": 1,
                "max": 100,
                "fee": 100,
                "sdrCode": "102000"
            }
        ],
        "status": {
            "id": 1,
            "name": "Active",
            "description": "Active"
        },
        "description": "Check Payment",
        "createdAt": "2020-07-06 11:35:05",
        "createdBy": {
            "id": 1,
            "name": "nbc-admin"
        },
        "updatedAt": "2020-07-06 11:35:06",
        "updatedBy": {
            "id": 1,
            "name": "nbc-admin"
        }
    }
}
```