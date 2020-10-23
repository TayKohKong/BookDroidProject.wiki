## Get List

### Endpoint
`*GET*` */api/v1/operation-types


### Response Structure
```json
## Get List

### Endpoint
`*GET*` */api/v1/debit-cap-thresholds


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
            "debitCapFigure": 1,
            "thresholdValue": 1,
            "currency": {
                "id": 1,
                "code": "USD",
                "name": "US Dollar"
            }
        },
        {
            "id": 2,
            "debitCapFigure": 1,
            "thresholdValue": 1,
            "currency": {
                "id": 2,
                "code": "KHR",
                "name": "Khmer Riel"
            }
        }
    ]
}
```
```