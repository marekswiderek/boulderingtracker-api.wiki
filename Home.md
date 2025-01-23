Welcome to the boulderingtracker-api wiki!

# Authentication

## SIGN-UP
Registers new user with default `user` role assigned.

### Endpoint
POST `/signup`

### Request params/payload
| Parameter  | Type | Description | Mandatory?|
| ------------- | ------------- | ------------- | ------------- |
| email | string | E-mail address | <ul><li> [x] </li></ul> |
| password | string | Password | <ul><li> [x] </li></ul> |
| name | string | First name | <ul><li> [x] </li></ul> |
| surname | string | Last name | <ul><li> [x] </li></ul> |

### Example request
```curl
curl --request POST \
  --url http://localhost:3000/signup \
  --header 'content-type: application/json' \
  --data '{
  "user": {
    "email": "marek@boulderingtracker.app",
    "password": "password",
    "name": "Marek",
    "surname": "Example"
  }
}
'
```

### Response parameters
Status parameters:
| Parameter  | Type | Description | 
| ------------- | ------------- | ------------- |
| code| bigint | ID of ascent |
| message | bigint | ID of user that registers an ascent |

Data parameters:
| Parameter  | Type | Description |
| ------------- | ------------- | ------------- |
| id | bigint | E-mail address |
| email | string | E-mail address |
| name | string | First name |
| surname | string | Last name |
| created_at | datetime | Timestamp when the record was first created in the database |

### Example response
```json
{
  "status": {
    "code": 200,
    "message": "Signed up succesfully."
  },
  "data": {
    "id": 35,
    "email": "marek@boulderingtracker.app",
    "name": "Marek",
    "surname": "Example",
    "created_at": "2025-01-23T17:20:54.978Z"
  }
}
```