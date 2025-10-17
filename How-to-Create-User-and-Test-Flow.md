# Step 1: Register a new user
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

# Step 2: Insert an OAuth2 client (DB step)
* PSQL code:
```
INSERT INTO oauth_clients (client_id, client_secret, redirect_uris, scopes, grant_types)
VALUES (
    'demo-client',
    'demo-secret',
    ARRAY['http://localhost:8080/callback'],
    'read write',
    ARRAY['authorization_code', 'refresh_token', 'client_credentials', 'password']
);
```

# Step 3: Request an authorization code
* Method: GET
* URL: `http://localhost:8080/authorize?response_type=code&client_id=demo-client&redirect_uri=http://localhost:3000/callback&scope=read%20write&state=xyz123&user_id=<USER_ID>`
* Response: `http://localhost:8080/callback?code=<AUTH_CODE>&state=xyz123`

# Step 4: Exchange authorization code for access & refresh tokens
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
# Step 5: Introspect access token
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
# Step 6: Refresh token flow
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
# Step 7: Client credentials flow
* Method: POST
* URL: http://localhost:8080/token
* Body: (x-www-form-urlencoded)
```
Key           | Value
grant_type    | client_credentials
client_id     | client123
client_secret | secret123
```
* Response:
```
{
  "access_token": "<NEW_ACCESS_TOKEN>",
  "expires_in": 3600,
  "token_type": "Bearer"
}
```
# Step 8: Password flow
* Method: POST
* URL: http://localhost:8080/token
* Body: (x-www-form-urlencoded)
```
Key           | Value
grant_type    | client_credentials
client_id     | client123
client_secret | secret123
username      | arnav
password      | StrongPass123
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