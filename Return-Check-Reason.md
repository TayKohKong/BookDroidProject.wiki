## Get List

### Endpoint
`*GET*` */api/v1/returned-check-reasons

### Params
* q: String (search include: code, name)
* currencyId: Long (required)
* statusId: Long
* payerPartyId: Long
* page: Int
* size: Int

### Sort (Default: createdAt,DESC)
* available key:
  * id
  * code
  * reason
  * status.{_id/code/description_}
  * payerParty.{_id/code/name_}
  * createdAt
  * updatedAt

### Response Structure
```json
{
    "status": {
        "errorCode": 0,
        "errorMessage": ""
    },
    "data": {
        "content": [
            {
                "id": 1,
                "status": {
                    "id": 1,
                    "name": "Active",
                    "description": "Active"
                },
                "code": "RCR001",
                "reason": "Returned Check Reason 1",
                "createdAt": "2020-07-08 07:35:46",
                "createdBy": {
                    "id": 1,
                    "name": "nbc-admin"
                },
                "updatedAt": "2020-07-08 07:35:48",
                "updatedBy": {
                    "id": 1,
                    "name": "nbc-admin"
                },
                "payerParty": {
                    "id": 1,
                    "name": "Creditor",
                    "description": null
                },
                "currency": {
                    "id": 1,
                    "code": "USD",
                    "name": "US Dollar"
                },
                "fee": 1000
            },
            {
                "id": 2,
                "status": {
                    "id": 1,
                    "name": "Active",
                    "description": "Active"
                },
                "code": "RCR002",
                "reason": "Returned Check Reason 2",
                "createdAt": "2020-07-08 07:35:46",
                "createdBy": {
                    "id": 1,
                    "name": "nbc-admin"
                },
                "updatedAt": "2020-07-08 07:35:48",
                "updatedBy": {
                    "id": 1,
                    "name": "nbc-admin"
                },
                "payerParty": {
                    "id": 2,
                    "name": "Debtor",
                    "description": null
                },
                "currency": {
                    "id": 1,
                    "code": "USD",
                    "name": "US Dollar"
                },
                "fee": 3000
            },
            {
                "id": 3,
                "status": {
                    "id": 1,
                    "name": "Active",
                    "description": "Active"
                },
                "code": "RCR003",
                "reason": "Returned Check Reason 3",
                "createdAt": "2020-07-08 07:35:46",
                "createdBy": {
                    "id": 1,
                    "name": "nbc-admin"
                },
                "updatedAt": "2020-07-08 07:35:48",
                "updatedBy": {
                    "id": 1,
                    "name": "nbc-admin"
                },
                "payerParty": {
                    "id": 3,
                    "name": "Both",
                    "description": null
                },
                "currency": {
                    "id": 1,
                    "code": "USD",
                    "name": "US Dollar"
                },
                "fee": 5000
            }
        ],
        "pagination": {
            "currentPage": 0,
            "pageSize": 20,
            "totalElements": 3,
            "totalPages": 1
        }
    }
}
```

## Get List Names

### Endpoint
`*GET*` */api/v1/operations/list-name*

### Param
type*: String (Static Values: payment/rejected)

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
            ]
        }
    ]
}
```
