# Authentication Actions
> Actions that handle sensitive user information, such as passwords, sessions and account details.

| Method | Endpoint             | Description                            |
|--------|----------------------|----------------------------------------|
| GET    | `/salt`              | Request to receive a user id and the corresponding salt |
| GET    | `/auth/{id}`         | Request to receive a new token         |
| PUT    | `/auth/{id}/{token}` | Request to extend a token's lifespan   |
| DELETE | `/auth/{id}/{token}` | Request to cancel a token's lifespan   |
| POST   | `/user`              | Request to register a new user         |
| DELETE | `/user/{id}/{token}` | Request to delete an existing user     |

## Salt
> GET `/salt`
### Request Body
- `email`: string - User's email address
```json
{
  "email": "amy@sally.com"
}
```
```sh
curl.exe -X GET 'http://localhost:4141/salt' -H 'Content-Type: application/json' -d '{ \"email\": \"amy@sally.com\" }'
```

### Response Body
- `id`: integer - the user's unique id
- `salt`: string - the user's salt
- `error`: string - information on what went wrong, if anything
  - `###` user not found
```json
{
  "id": "123456",
  "salt": "ghsdvl04e9tcuw34sfdsgd",
  "error": ""
}
```

## Login
> GET `/auth/{id}`
### Request Body
- `passkey`: string - The user's hashed password
```json
{
  "passkey": "89342tfoweflskdfiuhl"
}
```
```sh
curl.exe -X GET 'http://localhost:4141/auth/123456' -H 'Content-Type: application/json' -d '{ \"passkey\": \"89342tfoweflskdfiuhl\" }'
```

### Response Body
- `username`: string - the user's name
- `token`: string - the user's new authentication token
- `expires_at`: string - ISO8601 timestamp of when the token expires
- `error`: string - information on what went wrong, if anything
  - `###` user not found
  - `###` wrong password
```json
{
  "username": "Amy Sally",
  "token": "gfd8923hf0dsjf2ßjdfsa934tfg9tzdh8iseruwgo",
  "expires_at": "2026-03-05T00:00:00Z",
  "error": ""
}
```

## Extend
> PUT `/auth/{id}/{token}`
### Request Body
- `token`: string - the user's authentication token
```json
{ }
```
```sh
curl.exe -X PUT 'http://localhost:4141/auth/123456/gfd8923hf0dsjf2ßjdfsa934tfg9tzdh8iseruwgo' -H 'Content-Type: application/json'
```

### Response Body
- `expires_at`: string - ISO8601 timestamp of when the token expires
- `error`: string - information on what went wrong, if anything
  - `###` user not found
  - `###` invalid token
  - `###` expired token
```json
{
  "expires_at": "2026-03-05T00:00:00Z",
  "error": ""
}
```

## Logout
> DELETE `/auth/{id}/{token}`
### Request Body
- `token`: string - the user's authentication token
```json
{ }
```
```sh
curl.exe -X DELETE 'http://localhost:4141/auth/123456/gfd8923hf0dsjf2ßjdfsa934tfg9tzdh8iseruwgo' -H 'Content-Type: application/json'
```

### Response Body
- `error`: string - information on what went wrong, if anything
  - `###` user not found
  - `###` invalid token
  - `###` expired token
```json
{
  "error": ""
}
```

## Register
> POST `/user`
### Request Body
- `username`: string - The user's name
- `email`: string - User's email address
- `passkey`: string - The user's hashed password
```json
{
  "username": "Amy Sally",
  "email": "amy@sally.com",
  "passkey": "89342tfoweflskdfiuhl"
}
```
```sh
curl.exe -X POST 'http://localhost:4141/user' -H 'Content-Type: application/json' -d '{ \"username\":\"Amy Sally\",\"email\":\"amy@sally.com\",\"passkey\":\"89342tfoweflskdfiuhl\" }'
```

### Response Body
- `error`: string - information on what went wrong, if anything
  - `###` username already in use
  - `###` email already in use
  - `###` username and email already in use
```json
{
  "error": ""
}
```

## UnRegister
> DELETE `/user/{id}/{token}`
### Request Body
- `passkey`: string - The user's hashed password
- `token`: string - the user's authentication token

```json
{
  "passkey": "89342tfoweflskdfiuhl"
}
```
```sh
curl.exe -X DELETE 'http://localhost:4141/user/123456/gfd8923hf0dsjf2ßjdfsa934tfg9tzdh8iseruwgo' -H 'Content-Type: application/json' -d '{ \"passkey\":\"89342tfoweflskdfiuhl\" }'
```

### Response Body
- `error`: string - information on what went wrong, if anything
  - `###` user not found
  - `###` invalid token
  - `###` expired token
  - `###` invalid password
```json
{
  "error": ""
}
```