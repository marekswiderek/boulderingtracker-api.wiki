# Index Countries
Lists all countries.

## Authentication
No authenitaction needed.

## Endpoint
`/api/v1/countries`

## Request params/payload
No extra params/payload needed.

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
  }
]
```

# Show Country
Shows specific country.

## Authentication
No authenitaction needed.

## Endpoint
`/api/v1/countries/:id`

## Request params/payload
No params/payload needed.

## Example request
```curl
curl --request GET \
  --url http://localhost:3000/api/v1/countries/1
```

## Response parameters
| Parameter  | Type | Description | 
| ------------- | ------------- | ------------- |
| id  | bigint | ID of country |
| name  | string  | Name of country  |

## Example response
```bash
{
  "id": 1,
  "name": "Poland"
}
```