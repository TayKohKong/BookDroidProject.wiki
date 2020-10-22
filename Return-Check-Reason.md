:page-layout: docs
ifndef::env-site[]
:idprefix:
:icons: font
:toc: right
:toclevels: 5
:sectnums:
:sectnumlevels: 5
:idseparator: -
endif::[]

## Get List

### Endpoint
`*GET*` */api/v1/operations*

### Params
* q: String (search include: code, name)
* currencyId: Long (Default: currencyId=1[meaning USD])
* statusId: Long
* page: Int
* size: Int

### Sort (Default: createdAt,DESC)
* available key:
** id
** code
** name
** description
** status.{_id/code/description_}
** currency `->` operationLimitFees.currencyType.{_id/code/name_}
** operationType.{_id/code/name_}
** fee `->` operationLimitFees.fee
** min `->` operationLimitFees.min
** max `->` operationLimitFees.max
** sdrCode `->` operationLimitFees.sdrCode
** createdAt
** updatedAt
** createdBy
** updatedBy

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
                "code": "OT001",
                "name": "Check Payment",
                "description": "Check Payment",
                "status": {
                    "id": 1,
                    "name": "Active",
                    "description": "Active"
                },
                "currency": {
                    "id": 2,
                    "code": "KHR",
                    "name": "Khmer Riel"
                },
                "operationType": {
                    "id": 1,
                    "code": "OT001",
                    "name": "payment"
                },
                "min": 1000,
                "max": 10000,
                "fee": 400,
                "sdrCode": "101000",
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
            },
            {
                "id": 961,
                "code": "OT005",
                "name": "New Operation Type",
                "description": "We need new operation type",
                "status": {
                    "id": 1,
                    "name": "Active",
                    "description": "Active"
                },
                "currency": {
                    "id": 2,
                    "code": "KHR",
                    "name": "Khmer Riel"
                },
                "operationType": {
                    "id": 1,
                    "code": "OT001",
                    "name": "payment"
                },
                "min": 100,
                "max": 1000000000,
                "fee": 5000,
                "sdrCode": "002124",
                "createdAt": "2020-09-28 11:41:16",
                "createdBy": {
                    "id": 1,
                    "name": "nbc-admin"
                },
                "updatedAt": "2020-09-28 11:41:16",
                "updatedBy": null
            }
        ],
        "pagination": {
            "currentPage": 0,
            "pageSize": 2,
            "totalElements": 6,
            "totalPages": 3
        }
    }
}
```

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
