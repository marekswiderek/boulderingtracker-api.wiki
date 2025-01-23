# Index Regions
Lists all regions.

## Authentication
No authenitaction needed.

## Endpoint
GET `/api/v1/regions`

## Request params/payload
No extra params/payload needed.

## Example request
```
curl --request GET \
  --url http://localhost:3000/api/v1/regions
```

## Response parameters
| Parameter  | Type | Description | 
| ------------- | ------------- | ------------- |
| id  | bigint | ID of region |
| name  | string  | Name of region |
| boulders_count | integer | Total number of boulders available in this region |
| country_id| bigint | ID of associated country  |

## Example response
```json
[
  {
    "id": 2,
    "name": "Magic Wood",
    "boulders_count": 2,
    "country_id": 14
  },
  {
    "id": 3,
    "name": "Brody Iłżeckie",
    "boulders_count": 0,
    "country_id": 1
  }
]
```

# Show Region
Shows specific region and it's associated boulders.

## Authentication
No authenitaction needed.

## Endpoint
GET `/api/v1/regions/:id`

## Request params/payload
No params/payload needed.

## Example request
```curl
curl --request GET \
  --url http://localhost:3000/api/v1/regions/2
```

## Response parameters
Region data attributes:
| Parameter  | Type | Description | 
| ------------- | ------------- | ------------- |
| name  | string  | Name of region |
| boulders_count | integer | Total number of boulders available in this region |

Included relationships boulders data attributes:
| Parameter  | Type | Description | 
| ------------- | ------------- | ------------- |
| name  | string  | Name of region  |
| grade  | string  | Boulder problem grade  |
| ascents_count | integer | Number of ascents regarding this boulder problem |

## Example response
```bash
{
  "data": {
    "id": "2",
    "type": "region",
    "attributes": {
      "name": "Magic Wood",
      "boulders_count": 2
    },
    "relationships": {
      "boulders": {
        "data": [
          {
            "id": "39",
            "type": "boulder_without_ascents"
          },
          {
            "id": "40",
            "type": "boulder_without_ascents"
          }
        ]
      }
    }
  },
  "included": [
    {
      "id": "39",
      "type": "boulder_without_ascents",
      "attributes": {
        "name": "Dinos don't dyno",
        "grade": "7B",
        "ascents_count": 2
      }
    },
    {
      "id": "40",
      "type": "boulder_without_ascents",
      "attributes": {
        "name": "The gift",
        "grade": "7C",
        "ascents_count": 0
      }
    }
  ]
}
```

# Create Country
Creates new region record and returns it's data.

## Authentication
`Bearer JWT token` authentication needed for user with `admin` role assigned.

## Endpoint
POST `/api/v1/regions`

## Request params/payload
| Parameter  | Type | Description | Mandatory?|
| ------------- | ------------- | ------------- | ------------- |
| name  | string  | Name of region | <ul><li> [x] </li></ul> |
| country_id | bigint | ID of existing country | <ul><li> [x] </li></ul> |

## Example request
```curl
curl --request POST \
  --url http://localhost:3000/api/v1/regions \
  --header 'authorization: Bearer <<JWT_TOKEN>>' \
  --header 'content-type: application/json' \
  --data '{
  "region": {
    "name": "Brody Iłżeckie",
    "country_id": 1
  }
}'
```

## Response parameters
| Parameter  | Type | Description | 
| ------------- | ------------- | ------------- |
| id  | bigint | ID of country |
| name  | string  | Name of country  |
| boulders_count | integer | Total number of boulders available in this region |
| country_id | bigint | ID of associated country |
| created_at | datetime | Timestamp when the record was first created in the database |

## Example response
```bash
{
  "id": 4,
  "name": "Brody Iłżeckie",
  "boulders_count": 0,
  "country_id": 1,
  "created_at": "2025-01-22T14:54:12.298Z"
}
```

# Update Country
Updates existing region record and returns it's data after modification.

## Authentication
`Bearer JWT token` authentication needed for user with `admin` role assigned.

## Endpoint
PATCH/PUT `/api/v1/regions/:id`

## Request params/payload
| Parameter  | Type | Description | Mandatory?|
| ------------- | ------------- | ------------- | ------------- |
| name  | string  | Name of region | <ul><li> [ ] </li></ul> |
| country_id | bigint | ID of associated country  | <ul><li> [ ] </li></ul> |

## Example request
```curl
curl --request PUT \
  --url http://localhost:3000/api/v1/regions/4 \
  --header 'authorization: Bearer <<JWT_TOKEN>>' \
  --header 'content-type: application/json' \
  --data '{
  "region": {
    "name": "Brody-Iłżeckie"
  }
}'
```

## Response parameters
| Parameter  | Type | Description | 
| ------------- | ------------- | ------------- |
| id  | bigint | ID of country |
| name  | string  | Name of country  |
| boulders_count | integer | Total number of boulders available in this region |
| country_id | bigint | ID of associated country |
| updated_at| datetime | Timestamp of the most recent change to any of the data stored in the table. |

## Example response
```bash
{
  "name": "Brody-Iłżeckie",
  "country_id": 2,
  "id": 4,
  "boulders_count": 0,
  "updated_at": "2025-01-22T15:01:19.336Z"
}
```

# Delete Country
Destroys existing region record.

## Authentication
`Bearer JWT token` authentication needed for user with `admin` role assigned.

## Endpoint
DELETE `/api/v1/regions/:id`

## Request params/payload
No params/payload needed.

## Example request
```curl
curl --request DELETE \
  --url http://localhost:3000/api/v1/regions/1 \
  --header 'authorization: Bearer <<JWT_TOKEN>>'
```

## Response parameters
204 HTTP STATUS CODE - No Content

## Example response
204 HTTP STATUS CODE - No Content
```bash
```
