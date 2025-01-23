# Index Countries
Lists all countries.

## Authentication
No authenitaction needed.

## Endpoint
GET `/api/v1/countries`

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
GET `/api/v1/countries/:id`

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

# Create Country
Creates new country record and returns it's data.

## Authentication
`Bearer JWT token` authentication needed for user with `admin` role assigned.

## Endpoint
POST `/api/v1/countries`

## Request params/payload
| Parameter  | Type | Description | Mandatory?|
| ------------- | ------------- | ------------- | ------------- |
| name  | string  | Name of country  | <ul><li> [x] </li></ul> |

## Example request
```curl
curl --request POST \
  --url http://localhost:3000/api/v1/countries \
  --header 'authorization: Bearer <<JWT_TOKEN>>' \
  --header 'content-type: application/json' \
  --data '{
  "country": {
    "name": "Spain"
  }
}'
```

## Response parameters
| Parameter  | Type | Description | 
| ------------- | ------------- | ------------- |
| id  | bigint | ID of country |
| name  | string  | Name of country  |
| created_at | datetime | Timestamp when the record was first created in the database |

## Example response
```bash
{
  "id": 18,
  "name": "Spain",
  "created_at": "2025-01-22T13:57:47.154Z"
}
```

# Update Country
Updates existing country record and returns it's data after modification.

## Authentication
`Bearer JWT token` authentication needed for user with `admin` role assigned.

## Endpoint
PATCH/PUT `/api/v1/countries/:id`

## Request params/payload
| Parameter  | Type | Description | Mandatory?|
| ------------- | ------------- | ------------- | ------------- |
| name  | string  | Name of country  | <ul><li> [x] </li></ul> |

## Example request
```curl
curl --request PUT \
  --url http://localhost:3000/api/v1/countries/18 \
  --header 'authorization: Bearer <<JWT_TOKEN>>' \
  --header 'content-type: application/json' \
  --data '{
  "country": {
    "name": "Spain"
  }
}'
```

## Response parameters
| Parameter  | Type | Description | 
| ------------- | ------------- | ------------- |
| id  | bigint | ID of country |
| name  | string  | Name of country  |
| updated_at| datetime | Timestamp of the most recent change to any of the data stored in the table. |

## Example response
```bash
{
  "name": "Switzerland",
  "id": 18,
  "updated_at": "2025-01-22T14:11:17.553Z"
}
```

# Delete Country
Destroys existing country record.

## Authentication
`Bearer JWT token` authentication needed for user with `admin` role assigned.

## Endpoint
DELETE `/api/v1/countries/:id`

## Request params/payload
No params/payload needed.

## Example request
```curl
curl --request DELETE \
  --url http://localhost:3000/api/v1/countries/18 \
  --header 'authorization: Bearer <<JWT_TOKEN>>'
```

## Response parameters
204 HTTP STATUS CODE - No Content

## Example response
204 HTTP STATUS CODE - No Content
```bash
```
