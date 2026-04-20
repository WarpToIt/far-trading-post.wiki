# DB Name: `far-trader`

## Users
### Table: `actors`
🗝️id|human
---|---
int(32)|boolean

## Items
### Table: `item-prototypes`
🗝️id|name|category|value
---|---|---|---
int(32)|int(32)|string|int(32)

###Table: `item-categories`
🗝️id|name
---|---
int(32)|string

### Table: `value-trends`
🗝️category_id|🗝️timestamp_id|trend
---|---|---
int(32)|int(32)|float

### Table: `inventory`
🗝actor_id|🗝️item_uid|prototype_id|count|want
---|---|---|---|---
int(32)|int(32)|int(32)|int(32)|float

## Transactions
### Table: `ledger`
🗝️id|timestamp_id|target_id|source_id|prototype_id|count
---|---|---|---|---|---
int(32)|int(32)|int(32)|int(32)|int(32)|int(32)

## Meta
### Table: `timestamps`
🗝️id|timestamp
---|---
int(32)|datetime

***

> [!NOTE]
> `item-prototype` of `id` zero `0` should be "currency".

> [!NOTE]
> `actors` of `id` zero `0` should be "world" or "system".
