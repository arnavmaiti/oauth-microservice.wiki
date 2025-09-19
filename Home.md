# Introduction: 
Go-based OAuth 2.0 + OIDC Authorization Server with a React frontend, designed to run as microservices on Kubernetes.
## Points from Arnav:
* This is the initial project setup. A majority of items are taken from OpenAI idea generation. Plan is to start the implementation and change scope as I proceed forward.
* I love a Kubernetes based micro-service architecture. IAM is one of my favorite subjects for research. I want to implement this as a full fledged project which I can work on moving forward and publish some research if possible.


# Core Services:
* Auth Server (Go) – Implements OAuth2/OIDC, token issuance, discovery endpoints.
* User Management API (Go) – CRUD for users, roles, MFA settings.
* Client Management API (Go) – Manage registered applications (client IDs/secrets).
* Audit & Logging (Go) – Collects login/token usage events.
* React Dashboard – UI for admins and developers.
* PostgreSQL – Central datastore, run as a K8s StatefulSet.
* Redis – Session/cache store (optional).

# 🗺️ Roadmap

## Phase 1 – Core Infrastructure (✅ Done)
* Postgres + migrations.
* Go service skeleton + health/readiness probes.
* Helm + Kubernetes + Ingress for local dev.

## Phase 2 – OAuth2 Core (Auth Service) (✅ Done)

* Auth Service: /authorize, /token, /register.
* DB schema: users, clients, tokens, authorization codes.
* Migration version tracking.

## Phase 3 – Microservice Split

* Separate services:
  * Auth Service → OAuth2 flows.
  * User Service → user management.
  * Admin Service → admin dashboards (Go APIs + React UI).
* Shared Postgres schema.
* Introduce service-to-service auth.

## Phase 4 – Developer Portal Service
* Developer Service → client registration, key rotation, testing flows.
* ReactJS frontend for developers.
* Ingress / API gateway routes traffic to appropriate service.

## Phase 5 – Production Hardening & Advanced Features
* Vault Integration:
  * Store DB credentials, client secrets, JWT signing keys in Vault.
  * Pull secrets dynamically into services using Kubernetes auth (Kubernetes Auth Method).
* Horizontal Pod Autoscaling (HPA):
  * Define CPU/memory metrics for auth-service, user-service, developer-service.
  * Autoscale deployments based on load.
* PKCE support, refresh token rotation, fine-grained scopes.
* JWKS endpoint & .well-known/openid-configuration.
* Audit logging microservice.
* Optional: multi-tenancy, federation / external IdP.

# Key Benefits
* Vault Integration → removes secrets from Kubernetes Secrets, improves security posture.
* HPA → scales services dynamically under load, making IAM highly available.
* Keeps microservices loosely coupled, easier to scale individual components (auth-service vs user-service vs portals).

# 🏗 Proposed Repository Structure
```
auth-platform/
├── charts/                # Helm charts for deployment
│   ├── auth-service/
│   ├── user-service/
│   └── client-service/
├── services/
│   ├── auth-service/
│   │   ├── main.go
│   │   ├── handlers/
│   │   ├── models/
│   │   └── oauth/         # OAuth/OIDC logic
│   ├── user-service/
│   └── client-service/
├── pkg/
│   ├── config/            # Shared config loaders
│   ├── db/                # DB migrations & models
│   └── jwt/               # JWT signing/verification
├── frontend/              # React/Next.js dashboard
│   ├── components/
│   ├── pages/
│   └── api/
├── scripts/               # CI/CD & local tooling
├── k8s/                   # YAML manifests (optional)
├── docs/                  # Swagger/OpenAPI docs
└── Makefile               # Build commands
```

# 🔥 Why Go + K8s is Next-Level
* Performance & Scalability: Go handles concurrency better for high-volume token issuance.
* Real-World Alignment: Most IAM providers (Dex, Keycloak) are containerized and K8s-native.
* Cloud-Native Cred: Helm, CI/CD, microservices design = DevSecOps-friendly.
* Career Value: You’re now combining IAM, cloud-native, and Golang—huge in modern security engineering.
