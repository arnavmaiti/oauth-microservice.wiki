# Releases

* [v1.0.0](https://github.com/arnavmaiti/oauth-microservice/wiki/Version-1.0.0)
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

* [v2.0.0](https://github.com/arnavmaiti/oauth-microservice/wiki/Version-2.0.0)