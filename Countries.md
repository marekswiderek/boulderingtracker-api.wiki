# Index Countries
Returns serialized list of all countries.

## Authentication
No authenitaction needed.

## ENDPOINT
`/api/v1/countries`

## Request params/payload
No params/payload needed.

## Example request
```
curl --request GET \
  --url http://localhost:3000/api/v1/countries
```

## Response parameters
| Parameter  | Type | Description | 
| ------------- | ------------- | ------------- |
| id  | bigint | ID of country |
| name  | string  | Name of country  |

## Example response
```json
[
  {
    "id": 1,
    "name": "Poland"
  },
  {
    "id": 2,
    "name": "Germany"
  },
  {
    "id": 3,
    "name": "Czech Republic"
  },
  {
    "id": 14,
    "name": "Spain"
  },
  {
    "id": 17,
    "name": "Test"
  }
]
```