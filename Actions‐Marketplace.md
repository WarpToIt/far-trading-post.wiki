# Marketplace Actions
> Actions that handle items, transactions and users

> [!WARNING]
> Cutting "Time" as part of these mechanics for the time being.

> [!WARNING]
> Cutting "Currency" and making it a type of item.

| Method | Endpoint                               | Description                                                   |
|--------|----------------------------------------|---------------------------------------------------------------|
| GET    | `/inventory/{actor_id}`                | Request a complete listing of an actor's inventory            |
| POST   | `/inventory/{actor_id}`                | Request to add an item to an actor's inventory                |
| PUT    | `/inventory/{actor_id}`                | Request to modify the information of an actor's item entry    |
| PUT    | `/inventory/{actor_id}/{recipient_id}` | Request to move an item from one actor's inventory to another |
| DELETE | `/inventory/{actor_id}`                | Request to remove an item from an actor's inventory           |

## List
> GET `/inventory/{actor_id}`
### Request Body
- `token`: string - The user's new authentication token
```json
{
  "token": "gfd8923hf0dsjf2ßjdfsa934tfg9tzdh8iseruwgo"
}
```
```sh
curl.exe -X GET 'http://localhost:4141/inventory/123456' -H 'Content-Type: application/json' -d '{\"token\":\"gfd8923hf0dsjf2ßjdfsa934tfg9tzdh8iseruwgo\"}'
```

### Response Body
- `data`: array
  - `proto_id`: int - prototype id of the item
  - `uid`: int - The (per-user) unique id of the item
  - `count`: int - how many units are owned
  - `want`: number - how much the item is desired
- `error`: array
  - string - information on what went wrong, if anything
    - `###` user not found
    - `###` invalid token
    - `###` expired token
    - `###` inventory is empty
```json
{
  "data": [ {"proto_id": 234567, "uid": 345678, "count": 17, "want": 0.85} ], 
  "error": [ "" ]
}
```

## Give
> POST `/inventory/{actor_id}`
### Request Body
- `token`: string - The user's new authentication token
- `proto_id`: int - the id of the item's prototype
- `count`: int - how many of the item to give
- `want`: number - how much the item is desired (optional)
```json
{
  "token": "gfd8923hf0dsjf2ßjdfsa934tfg9tzdh8iseruwgo",
  "proto_id": 234567,
  "count": 17,
  "want": 0.85
}
```
```sh
curl.exe -X POST 'http://localhost:4141/inventory/123456' -H 'Content-Type: application/json' -d '{\"token\":\"gfd8923hf0dsjf2ßjdfsa934tfg9tzdh8iseruwgo\",\"proto_id\":234567,\"count\":17,\"want\":0.85}'
```

### Response Body
- `error`: array
  - string - information on what went wrong, if anything
    - `###` user not found
    - `###` invalid token
    - `###` expired token
    - `###` invalid item prototype id
```json
{
  "error": [ "" ]
}
```

## Edit
> PUT `/inventory/{actor_id}`
### Request Body
- `token`: string - The user's new authentication token
- `uid`: int - The (per-user) unique id of the item
- `count`: int - what to set the item's count to (optional)
- `want`: number - what to set the item's want to (optional)
```json
{
  "token": "gfd8923hf0dsjf2ßjdfsa934tfg9tzdh8iseruwgo",
  "uid": 345678,
  "count": 17,
  "want": 0.85
}
```
```sh
curl.exe -X PUT 'http://localhost:4141/inventory/123456/654321' -H 'Content-Type: application/json' -d '{\"token\":\"gfd8923hf0dsjf2ßjdfsa934tfg9tzdh8iseruwgo\",\"uid\":345678,\"count\":17,\"want\":0.85}'
```

### Response Body
- `error`: array
  - string - information on what went wrong, if anything
    - `###` user not found
    - `###` invalid token
    - `###` expired token
    - `###` invalid item uid
```json
{
  "error": [ "" ]
}
```

## Transfer
> PUT `/inventory/{actor_id}/{recipient_id}`
### Request Body
- `token`: string - The user's new authentication token
- `uid`: int - The (per-user) unique id of the item
- `count`: int - how many of the item to transfer
```json
{
  "token": "gfd8923hf0dsjf2ßjdfsa934tfg9tzdh8iseruwgo",
  "uid": 345678,
  "count": 17
}
```
```sh
curl.exe -X PUT 'http://localhost:4141/inventory/123456/654321' -H 'Content-Type: application/json' -d '{\"token\":\"gfd8923hf0dsjf2ßjdfsa934tfg9tzdh8iseruwgo\",\"uid\":345678,\"count\":17}'
```

### Response Body
- `uid`: string - The (per-user) unique id of the item at the recipient
- `error`: array
  - string - information on what went wrong, if anything
    - `###` user not found
    - `###` target not found
    - `###` invalid token
    - `###` expired token
    - `###` invalid item uid
```json
{
  "uid": 456789,
  "error": [ "" ]
}
```

## Remove
> DELETE `/inventory/{actor_id}`
### Request Body
- `token`: string - The user's new authentication token
- `uid`: int - The (per-user) unique id of the item
- `count`: int - how many of the item to delete (optional)
```json
{
  "token": "gfd8923hf0dsjf2ßjdfsa934tfg9tzdh8iseruwgo",
  "uid": 345678,
  "count": 17
}
```
```sh
curl.exe -X DELETE 'http://localhost:4141/inventory/123456/654321' -H 'Content-Type: application/json' -d '{\"token\":\"gfd8923hf0dsjf2ßjdfsa934tfg9tzdh8iseruwgo\",\"uid\":345678,\"count\":17}'
```

### Response Body
- `error`: array
  - string - information on what went wrong, if anything
    - `###` user not found
    - `###` invalid token
    - `###` expired token
    - `###` invalid item uid
```json
{
  "error": [ "" ]
}
```