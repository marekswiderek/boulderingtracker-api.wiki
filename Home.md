Welcome to the boulderingtracker-api wiki!

# Authentication
Succesfully login request provides `Bearer <<JWT_TOKEN>>` - it can be used to authenticate user requests. Logout request revokes `<<JWT_TOKEN>>` and it won't be able to authenticate user requests anymore. 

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
| code| bigint | RESPONSE HTTP STATUS CODE |
| message | bigint | RESPONSE MESSAGE |

Data parameters:
| Parameter  | Type | Description |
| ------------- | ------------- | ------------- |
| id | bigint | ID of created user |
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

## LOGIN
Sign-ins user and returns authentication headers.

### Endpoint
POST `/login`

### Request params/payload
| Parameter  | Type | Description | Mandatory?|
| ------------- | ------------- | ------------- | ------------- |
| email | string | E-mail address | <ul><li> [x] </li></ul> |
| password | string | Password | <ul><li> [x] </li></ul> |

### Example request
```curl
curl --request POST \
  --url http://localhost:3000/login \
  --header 'content-type: application/json' \
  --data '{
  "user": {
    "email": "marek@boulderingtracker.app",
    "password": "password"
  }
}'
```

### Response parameters
Status parameters:
| Parameter  | Type | Description | 
| ------------- | ------------- | ------------- |
| code| bigint | RESPONSE HTTP STATUS CODE |
| message | bigint | RESPONSE MESSAGE |

Data parameters:
| Parameter  | Type | Description |
| ------------- | ------------- | ------------- |
| id | bigint | ID of created user |
| email | string | E-mail address |
| name | string | First name |
| surname | string | Last name |
| created_at | datetime | Timestamp when the record was first created in the database |

### Example response
```json
{
  "status": {
    "code": 200,
    "message": "Logged in succesfully."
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

### Response authorization header - Bearer <<JWT_TOKEN>>
This request allows us to acquire `Bearer <<JWT_TOKEN>>` authorization header which further allows us to authenitcate as logged-in user. Authentication and authorization for secured requests will require `Bearer <<JWT_TOKEN>>` to be included in request Authorization header.
| NAME | VALUE |
| ------------- | ------------- |
| authorization | Bearer eyJhbGciOiJIUzI1NiJ9.eyJqdGkiOiIyYzhjM2NkMy1iYjg1LTRlZGEtODdkNC00OWZhM2ZjMzM0ZTUiLCJzdWIiOiIzNSIsInNjcCI6InVzZXIiLCJhdWQiOm51bGwsImlhdCI6MTczNzcyMDY1NCwiZXhwIjoxNzM3NzIyNDU0fQ.SMsRCoIhltQyqmHyOLQ_Ps1925i70hqMUz2f782suSU |

## LOGOUT
Sign-outs user and revokes his `Bearer <<JWT_TOKEN>>`.

### Endpoint
DELETE `/logout`

### Request authentication
`Bearer JWT token` authentication needed.

### Request params/payload
No extra params/payload needed.

### Example request
```curl
curl --request DELETE \
  --url http://localhost:3000/logout \
  --header 'authorization: Bearer eyJhbGciOiJIUzI1NiJ9.eyJqdGkiOiIyYzhjM2NkMy1iYjg1LTRlZGEtODdkNC00OWZhM2ZjMzM0ZTUiLCJzdWIiOiIzNSIsInNjcCI6InVzZXIiLCJhdWQiOm51bGwsImlhdCI6MTczNzcyMDY1NCwiZXhwIjoxNzM3NzIyNDU0fQ.SMsRCoIhltQyqmHyOLQ_Ps1925i70hqMUz2f782suSU'
```

### Response parameters
| Parameter  | Type | Description | 
| ------------- | ------------- | ------------- |
| status | bigint | RESPONSE HTTP STATUS CODE |
| message | bigint | RESPONSE MESSAGE |

### Example response
```json
{
  "status": 200,
  "message": "Logged out succesfully."
}
```

### Response authorization header - Bearer <<JWT_TOKEN>>
This request revokes `Bearer <<JWT_TOKEN>>` - he can't be used anymore to authenticate secured requests. New token will be generated after logging-in.