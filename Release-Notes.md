# :rocket: Releases

<details>
  <summary>v1.0.0</summary>

  * [Read more here](https://github.com/arnavmaiti/oauth-microservice/wiki/Version-1.0.0)
  * Postgres Setup
    * Deployment + PersistentVolumeClaim
    * Secret for DB credentials
    * Environment variable support in auth-service
  * Migrations
    * Migration SQL scripts handled via ConfigMap
    * InitContainer / Job approach with version tracking
    * Automatic run on Helm install/upgrade
    * Rollback support included
  * Auth-Service
    * Dockerized app
    * Health check /health (liveness)
    * Readiness check /ready (for schema migration)
    * Configurable via environment variables
    * Works with Postgres connection
  * Ingress
    * Helm template updated
    * Host configurable (auth.local for dev)
    * TLS optional / disabled for local dev
  * Docker / Helm Integration
    * Local Docker images handled
    * Helm upgrade/install flow tested
    * Values.yaml supports dev vs prod differences
</details>

<details>
<summary>v2.0.0</summary>

  * [Read more here](https://github.com/arnavmaiti/oauth-microservice/wiki/Version-2.0.0)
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
</details>