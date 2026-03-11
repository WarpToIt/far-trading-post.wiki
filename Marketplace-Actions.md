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
| PUT    | `/inventory/{actor_id}/{recipient_id}` | Request to move an item from one actor's inventory to another |
| DELETE | `/inventory/{actor_id}`                | Request to remove an item from an actor's inventory           |

## GET `/inventory/{actor_id}`
### Request Body
- `token`: string - The user's new authentication token
```json
{
  "token": "gfd8923hf0dsjf2ßjdfsa934tfg9tzdh8iseruwgo"
}
```
```sh
curl -X GET 'https://localhost:4141/inventory/123456' -H 'Content-Type: application/json' -d '{"token":"gfd8923hf0dsjf2ßjdfsa934tfg9tzdh8iseruwgo"}'
```

### Response Body
- `data`: array
  - `owner_id`: - The user id of the owner
  - `proto_id`: int - prototype id of the item
  - `uid`: int - The (per-user) unique id of the item
  - `count`: int - how many units owned
  - `want`: number - how much the item is desired
- `error`: string - information on what went wrong, if anything
  - `###` user not found
  - `###` invalid token
  - `###` expired token
  - `###` inventory is empty
```json
{
  "data": [ {"owner_id": 123456, "proto_id": 234567, "uid": 345678, "count": 17, "want": 0.85} ], 
  "error": ""
}
```