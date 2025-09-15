# :sparkles: Version 2.0.0

## :rocket: New Features
* PostGRES schema updated with new tables
* Following endpoints implemented:
```
Endpoint           | Method | Purpose
/register          | POST   | Create new users in Postgres
/authorize         | GET    | Initiate OAuth2 authorization code flow
/token             | POST   | Exchange authorization code for access token & refresh token; supports refresh token flow
/introspect        | POST   | Validate access token and return metadata (user, scopes, expiry)
/revoke (optional) | POST   | Revoke access or refresh tokens
```

## :bug: Bug Fixes
* Nothing here

## :book: How to Create User and Test Flow
### Step 1: Register a new user
* Method: POST
* URL: http://localhost:8080/register 
* Headers: Content-Type: application/json
* Body: (raw JSON)
```
{
  "username": "arnav",
  "email": "arnav@example.com",
  "password": "StrongPass123"
}
```
* Response:
```
{
  "id": "<USER_ID>",
  "username": "arnav",
  "email": "arnav@example.com"
}
```

### Step 2: Insert an OAuth2 client (DB step)
* PSQL code:
```
INSERT INTO oauth_clients (id, client_id, client_secret, redirect_uris, scopes, created_at, updated_at)
VALUES (
    gen_random_uuid(),
    'client123',
    'secret123',
    ARRAY['http://localhost:8080/callback'],
    ARRAY['openid'],
    NOW(),
    NOW()
);
```

### Step 3: Request an authorization code
* Method: GET
* URL: http://localhost:8080/authorize?response_type=code&client_id=client123&redirect_uri=http://localhost:8080/callback&scope=openid&user_id=<USER_ID>
* Response: http://localhost:8080/callback?code=<AUTH_CODE>

### Step 4: Exchange authorization code for access & refresh tokens
* Method: POST
* URL: http://localhost:8080/token
* Body: (x-www-form-urlencoded)
```
Key           | Value
grant_type    | authorization_code
code          | <AUTH_CODE>
client_id     | client123
client_secret | secret123
redirect_uri  | http://localhost:8080/callback
```
* Response:
```
{
  "access_token": "<ACCESS_TOKEN>",
  "refresh_token": "<REFRESH_TOKEN>",
  "expires_in": 3600,
  "token_type": "Bearer"
}
```
### Step 5: Introspect access token
* Method: POST
* URL: http://localhost:8080/introspect
* Body: (x-www-form-urlencoded)
```
Key           | Value
token         | <ACCESS_TOKEN>
client_id     | client123
client_secret | secret123
```
* Response:
```
{
  "active": true,
  "user_id": "<USER_ID>",
  "expires_at": "2025-09-14T21:00:00Z"
}
```
### Step 6: Refresh token flow
* Method: POST
* URL: http://localhost:8080/token
* Body: (x-www-form-urlencoded)
```
Key           | Value
grant_type    | refresh_token
refresh_token | <REFRESH_TOKEN>
client_id     | client123
client_secret | secret123
```
* Response:
```
{
  "access_token": "<NEW_ACCESS_TOKEN>",
  "refresh_token": "<NEW_REFRESH_TOKEN>",
  "expires_in": 3600,
  "token_type": "Bearer"
}
```