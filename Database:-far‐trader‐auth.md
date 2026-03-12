# DB Name: `far-trader-auth`

## Users
### Table: `users`
🗝️id|name|email|passkey|salt
---|---|---|---|---
int(32)|string|string|string|string

## Permissions
### Table: `permissions`
🗝️id|name
---|---
int(32)|string

### Table: `user-permissions`
🗝️user_id|🗝️permission_id
---|---
int(32)|int(32)