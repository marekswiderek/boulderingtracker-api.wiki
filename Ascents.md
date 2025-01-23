# Index Ascents
Lists all ascents.

## Authentication
No authenitaction needed.

## Endpoint
GET `/api/v1/ascents`

## Request params/payload
No extra params/payload needed.

## Example request
```
curl --request GET \
  --url http://localhost:3000/api/v1/ascents
```

## Response parameters
| Parameter  | Type | Description | 
| ------------- | ------------- | ------------- |
| id  | bigint | ID of ascent |
| user_id | bigint | ID of user that registers an ascent |
| boulder_id | bigint | Id of boulder problem that user has finished |
| ascent_date | date | Date of an ascent |
| attempts | integer | Number of attempts user needed to finish the boulder problem |

## Example response
```json
[
  {
    "id": 3,
    "user_id": 1,
    "boulder_id": 39,
    "ascent_date": "2025-01-20",
    "attempts": 2
  },
  {
    "id": 5,
    "user_id": 34,
    "boulder_id": 39,
    "ascent_date": "2025-01-20",
    "attempts": 1
  }
]
```

# Show Ascent
Shows specific ascent.

## Authentication
No authenitaction needed.

## Endpoint
GET `/api/v1/ascents/:id`

## Request params/payload
No params/payload needed.

## Example request
```curl
curl --request GET \
  --url http://localhost:3000/api/v1/ascents/3
```

## Response parameters
| Parameter  | Type | Description | 
| ------------- | ------------- | ------------- |
| id  | bigint | ID of ascent |
| user_id | bigint | ID of user that registers an ascent |
| boulder_id | bigint | Id of boulder problem that user has finished |
| ascent_date | date | Date of an ascent |
| attempts | integer | Number of attempts user needed to finish the boulder problem |

## Example response
```bash
{
  "id": 3,
  "user_id": 1,
  "boulder_id": 39,
  "ascent_date": "2025-01-20",
  "attempts": 2
}
```

# Create Ascent
Creates new ascent record and returns it's data.

## Authentication
`Bearer JWT token` authentication needed for user with default `user` role assigned.

## Endpoint
POST `/api/v1/ascents`

## Request params/payload
| Parameter  | Type | Description | Mandatory?|
| ------------- | ------------- | ------------- | ------------- |
| boulder_id | bigint | Id of boulder problem that user has finished | <ul><li> [x] </li></ul> |
| ascent_date | date | Date of an ascent | <ul><li> [x] </li></ul> |
| attempts | integer | Number of attempts user needed to finish the boulder problem | <ul><li> [x] </li></ul> |

## Example request
```curl
curl --request POST \
  --url http://localhost:3000/api/v1/ascents \
  --header 'authorization: Bearer <<JWT_TOKEN>>' \
  --header 'content-type: application/json' \
  --data '{
  "ascent": {
    "boulder_id": 39,
    "ascent_date": "2025-01-23",
    "attempts": 7
  }
}'
```

## Response parameters
| Parameter  | Type | Description | 
| ------------- | ------------- | ------------- |
| id  | bigint | ID of ascent |
| user_id | bigint | ID of user that registers an ascent |
| boulder_id | bigint | Id of boulder problem that user has finished |
| ascent_date | date | Date of an ascent |
| attempts | integer | Number of attempts user needed to finish the boulder problem |
| created_at | datetime | Timestamp when the record was first created in the database |

## Example response
```bash
{
  "id": 6,
  "user_id": 1,
  "boulder_id": 39,
  "ascent_date": "2025-01-23",
  "attempts": 7,
  "created_at": "2025-01-23T13:58:25.634Z"
}
```

# Update Ascent
Updates existing ascent record and returns it's data after modification.

## Authentication
`Bearer JWT token` authentication needed for user with default `user` role assigned. User can update only ascents that have been created by himself (`current_user.id == ascents.user_id` verification).

## Endpoint
PATCH/PUT `/api/v1/ascents/:id`

## Request params/payload
| Parameter  | Type | Description | Mandatory?|
| ------------- | ------------- | ------------- | ------------- |
| boulder_id | bigint | Id of boulder problem that user has finished | <ul><li> [ ] </li></ul> |
| ascent_date | date | Date of an ascent | <ul><li> [ ] </li></ul> |
| attempts | integer | Number of attempts user needed to finish the boulder problem | <ul><li> [ ] </li></ul> |


## Example request
```curl
curl --request PUT \
  --url http://localhost:3000/api/v1/ascents/6 \
  --header 'authorization: Bearer <<JWT_TOKEN>>' \
  --header 'content-type: application/json' \
  --data '{
  "ascent": {
    "attempts": 12
  }
}'
```

## Response parameters
| Parameter  | Type | Description | 
| ------------- | ------------- | ------------- |
| id  | bigint | ID of ascent |
| user_id | bigint | ID of user that registers an ascent |
| boulder_id | bigint | Id of boulder problem that user has finished |
| ascent_date | date | Date of an ascent |
| attempts | integer | Number of attempts user needed to finish the boulder problem |
| updated_at | datetime | Timestamp of the most recent change to any of the data stored in the table |

## Example response
```bash
{
  "attempts": 12,
  "user_id": 1,
  "boulder_id": 39,
  "id": 6,
  "ascent_date": "2025-01-23",
  "updated_at": "2025-01-23T14:07:45.022Z"
}
```

# Delete Ascent
Destroys existing ascent record.

## Authentication
`Bearer JWT token` authentication needed for user with default `user` role assigned. User can delete only ascents that have been created by himself (`current_user.id == ascents.user_id` verification).

## Endpoint
DELETE `/api/v1/ascents/:id`

## Request params/payload
No params/payload needed.

## Example request
```curl
curl --request DELETE \
  --url http://localhost:3000/api/v1/ascents/6 \
  --header 'authorization: Bearer <<JWT_TOKEN>>'
```

## Response parameters
204 HTTP STATUS CODE - No Content

## Example response
204 HTTP STATUS CODE - No Content
```bash
```
