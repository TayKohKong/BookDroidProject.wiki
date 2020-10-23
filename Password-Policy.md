## Get Password Policy

### Endpoint
`*GET*` */api/v1/password-policy*

### Response Structure
```json
{
    "status": {
        "errorCode": 0,
        "errorMessage": ""
    },
    "data": {
        "id": 1,
        "resetIn": 180,
        "notifyBefore": 15,
        "minNumUpperLetter": 1,
        "minNumLowerLetter": 1,
        "minNumNumeric": 1,
        "minNumSpecialChar": 1,
        "minLength": 8,
        "loginAttempt": 5,
        "freezeTime": 5,
        "uniquePasswordIn": 100
    }
}
```

## Get Password Policy Complexity

### Endpoint
`*GET*` */api/v1/password-policy/complexity*

### Response Structure
```json
{
    "status": {
        "errorCode": 0,
        "errorMessage": ""
    },
    "data": {
        "minNumUpperLetter": 1,
        "minNumLowerLetter": 1,
        "minNumNumeric": 1,
        "minNumSpecialChar": 1,
        "minLength": 8
    }
}
```