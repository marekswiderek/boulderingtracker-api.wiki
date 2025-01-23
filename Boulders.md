# Index Boulders
Lists all boulders.

## Authentication
No authenitaction needed.

## Endpoint
GET `/api/v1/boulders`

## Request params/payload
No extra params/payload needed.

## Example request
```
curl --request GET \
  --url http://localhost:3000/api/v1/boulders
```

## Response parameters
| Parameter  | Type | Description | 
| ------------- | ------------- | ------------- |
| id  | bigint | ID of boulder |
| name  | string  | Name of boulder |
| grade | string  | Grade of this boulder problem  |
| ascents_count | integer | Number of total ascents of this boulder  |
| region_id | bigint | ID of associated region  |

## Example response
```json
[
  {
    "id": 40,
    "name": "The gift",
    "grade": "7C",
    "ascents_count": 0,
    "region_id": 2
  },
  {
    "id": 39,
    "name": "Dinos don't dyno",
    "grade": "7B",
    "ascents_count": 2,
    "region_id": 2
  }
]
```

# Show Boulder
Shows specific boulder.

## Authentication
No authenitaction needed.

## Endpoint
GET `/api/v1/boulders/:id`

## Request params/payload
No params/payload needed.

## Example request
```curl
curl --request GET \
  --url http://localhost:3000/api/v1/boulders/39
```

## Response parameters

Boulder data parameters:
| Parameter  | Type | Description | 
| ------------- | ------------- | ------------- |
| name  | string  | Name of boulder |
| grade | string  | Grade of this boulder problem  |
| ascents_count | integer | Number of total ascents of this boulder  |

Included relationships ascents data attributes:
| Parameter  | Type | Description | 
| ------------- | ------------- | ------------- |
| user_id | bigint | ID of user registering ascent |
| ascent_date | date | Date when ascent has been done by user  |
| attempts | integer | Number of attempts needed to finish the boulder problem  |


## Example response
```bash
{
  "data": {
    "id": "39",
    "type": "boulder",
    "attributes": {
      "name": "Dinos don't dyno",
      "grade": "7B",
      "ascents_count": 2
    },
    "relationships": {
      "ascents": {
        "data": [
          {
            "id": "3",
            "type": "ascent"
          },
          {
            "id": "5",
            "type": "ascent"
          }
        ]
      }
    }
  },
  "included": [
    {
      "id": "3",
      "type": "ascent",
      "attributes": {
        "user_id": 1,
        "ascent_date": "2025-01-20",
        "attempts": 2
      }
    },
    {
      "id": "5",
      "type": "ascent",
      "attributes": {
        "user_id": 34,
        "ascent_date": "2025-01-20",
        "attempts": 1
      }
    }
  ]
}
```

# Create Boulder
Creates new boulder record and returns it's data.

## Authentication
`Bearer JWT token` authentication needed for user with `admin` role assigned.

## Endpoint
POST `/api/v1/regions`

## Request params/payload
| Parameter  | Type | Description | Mandatory?|
| ------------- | ------------- | ------------- | ------------- |
| name  | string  | Name of boulder | <ul><li> [x] </li></ul> |
| grade | string  | Name of boulder | <ul><li> [x] </li></ul> |
| region_id | bigint | Name of boulder | <ul><li> [x] </li></ul> |

## Example request
```curl
curl --request POST \
  --url http://localhost:3000/api/v1/boulders \
  --header 'authorization: Bearer <<JWT_TOKEN>>' \
  --header 'content-type: application/json' \
  --data '{
  "boulder": {
    "name": "Gulliver Kante",
    "grade": "7A+",
    "region_id": 2
  }
}'
```

## Response parameters
| Parameter  | Type | Description | 
| ------------- | ------------- | ------------- |
| id  | bigint | ID of boulder |
| name  | string  | Name of boulder |
| grade | string  | Grade of this boulder problem  |
| ascents_count | integer | Number of total ascents of this boulder  |
| region_id | bigint | ID of associated region  |
| created_at | datetime | Timestamp when the record was first created in the database |

## Example response
```bash
{
  "id": 43,
  "name": "Gulliver Kante",
  "grade": "7A+",
  "ascents_count": 0,
  "region_id": 2,
  "created_at": "2025-01-23T13:25:50.276Z"
}
```

# Update Boulder
Updates existing boulder record and returns it's data after modification.

## Authentication
`Bearer JWT token` authentication needed for user with `admin` role assigned.

## Endpoint
PATCH/PUT `/api/v1/boulders/:id`

## Request params/payload
| Parameter  | Type | Description | Mandatory?|
| ------------- | ------------- | ------------- | ------------- |
| id | bigint | Name of boulder | <ul><li> [ ] </li></ul> |
| name  | string  | Name of boulder | <ul><li> [ ] </li></ul> |
| grade | string  | Name of boulder | <ul><li> [ ] </li></ul> |
| region_id | bigint | Name of boulder | <ul><li> [ ] </li></ul> |

## Example request
```curl
curl --request PUT \
  --url http://localhost:3000/api/v1/boulders/43 \
  --header 'authorization: Bearer <<JWT_TOKEN>>' \
  --header 'content-type: application/json' \
  --data '{
  "boulder": {
    "grade": "7B"
  }
}'
```

## Response parameters
| Parameter  | Type | Description | 
| ------------- | ------------- | ------------- |
| id  | bigint | ID of boulder |
| name  | string  | Name of boulder |
| grade | string  | Grade of this boulder problem  |
| ascents_count | integer | Number of total ascents of this boulder  |
| region_id | bigint | ID of associated region  |
| updated_at | datetime | Timestamp of the most recent change to any of the data stored in the table |


## Example response
```bash
{
  "grade": "7B",
  "region_id": 2,
  "id": 43,
  "name": "Gulliver Kante",
  "ascents_count": 0,
  "updated_at": "2025-01-23T13:27:43.721Z"
}
```

# Delete Boulder
Destroys existing boulder record.

## Authentication
`Bearer JWT token` authentication needed for user with `admin` role assigned.

## Endpoint
DELETE `/api/v1/boulders/:id`

## Request params/payload
No params/payload needed.

## Example request
```curl
curl --request DELETE \
  --url http://localhost:3000/api/v1/boulders/43 \
  --header 'authorization: Bearer <<JWT_TOKEN>>'
```

## Response parameters
204 HTTP STATUS CODE - No Content

## Example response
204 HTTP STATUS CODE - No Content
```bash
```
