# Digital Twins Kubernetes manifests

Plain Kubernetes manifests for deploying the **Digital Twins platform** (APIs, background workers, web front-ends) and the **Portal** (frontend and backend) to a cluster. Traffic is routed with the **Gateway API** (`HTTPRoute`).

Hostnames, the gateway, image registry URLs and credentials are placeholders (`example.com`, `example-gateway`, `registry.example.com`, `<CHANGE_ME>`). Every image is tagged `:latest`.

---

## Repository layout

```
manifests/
├── digital-twin-services/          # namespace: digitaltwins
│   ├── common/                     # secrets that several services share
│   │   └── keycloak/               #   keycloak-credentials (OIDC client)
│   ├── api/                        # REST APIs (port 8080)
│   │   ├── digital-twin/
│   │   ├── digital-twin-builder/
│   │   ├── fragment-registry/
│   │   └── widget-registry/
│   ├── services/                   # queue-driven background workers
│   │   ├── common/manifests/       #   RBAC: ServiceAccount, ClusterRoles, bindings
│   │   ├── digital-twin-orchestrator/
│   │   ├── fragment-publishing/    #   + BuildKit daemon
│   │   └── widget-publishing/
│   └── web/                        # micro-frontends (port 3001)
│       ├── data-source-catalog/
│       ├── digital-twin/
│       ├── digital-twin-builder/
│       ├── fragment-registry/
│       └── widget-registry/
└── portal/                         # namespace: portal
    ├── backend/                    # Node.js API (port 3000), 2 replicas + PDB
    ├── frontend/                   # Vite SPA (port 3000 → service port 80)
    └── httproute-web.yaml          # routes /v1/api, /socket.io, … → backend; / → frontend
```


---

## Components

### Digital Twin APIs (`digitaltwins` namespace)

| Component | Route prefix | Database | Talks to |
|---|---|---|---|
| `digital-twin` | `/digital-twin-api` | `digitaltwin` | RabbitMQ, fragment and widget registries, Keycloak |
| `digital-twin-builder` | `/digital-twin-builder-api` | `digitaltwindraft` | fragment and widget registries, Keycloak |
| `fragment-registry` | `/fragment-registry-api` | `fragment` | RabbitMQ, S3 (`dt-fragments`), Keycloak |
| `widget-registry` | `/widget-registry-api` | `widget` | RabbitMQ, S3 (`widgets`), digital-twin and builder APIs, Keycloak |

### Background workers

| Component | Consumes | Notes |
|---|---|---|
| `digital-twin-orchestrator` | `digital-twins.jobs.*` | Creates twin deployments, services and HTTPRoutes at runtime. Runs as the `resource-deployer` service account |
| `digital-twin-orchestrator-delete` | delete jobs | Same image, tears twins down |
| `fragment-publishing-service` | `fragments.jobs.publish` / `.delete` | Builds fragment images through BuildKit and pushes them to the image registry using `image-registry-secret` |
| `buildkit` | – | Image builder used by fragment publishing. Runs **privileged** |
| `widget-publishing-service` | `widgets.jobs.publish` | Stores widgets in S3 (`widgets`) |

### Web front-ends

`data-source-catalog`, `digital-twin`, `digital-twin-builder`, `fragment-registry` and `widget-registry` front-ends listen on port **3001** and are exposed at `/<name>-web`.

### Portal (`portal` namespace)

- **portal-backend**: 2 replicas with a `PodDisruptionBudget`. Uses Postgres (`platform` DB), Redis, RabbitMQ and Keycloak.
- **portal-frontend**: 2 replicas.
- **httproute-web.yaml**: sends `/v1/api`, `/v1/webhook`, `/protected`, `/health-check`, `/docs` and `/socket.io` to the backend, and everything else to the frontend.

### RBAC

`services/common/manifests/` defines the `resource-deployer` service account and two **cluster-wide** roles. `resource-deployer-role` lets the orchestrator create and delete namespaces, deployments, services, secrets and HTTPRoutes. `dt-engine-reader` gives the `default` service account in `digitaltwins` read-only access to the same kinds of objects.

---

## Prerequisites

These must exist already. They are **not** part of this repository.

| Dependency | Expected address |
|---|---|
| Gateway API CRDs and a `Gateway` | `example-gateway` in `example-gateway-namespace`, listener `example-listener` |
| PostgreSQL | `postgres.database.svc.cluster.local:5432` (pooler: `postgres-pooler.database.svc.cluster.local:6432`) |
| RabbitMQ | `rabbitmq.rabbitmq.svc.cluster.local:5672` |
| S3-compatible storage (e.g. RustFS) | `s3.storage.svc.cluster.local:9000`, buckets `dt-fragments`, `widgets`, `dt-ml-models`, `dt-twin-archives` |
| Redis (portal) | `redis.redis.svc.cluster.local:6379` |
| Kafka (orchestrator) | `kafka.kafka.svc.cluster.local:9092` |
| Keycloak | realm `digital-twins`, audience `portal-api` |
| Image registry | `registry.example.com`. If an `imagePullSecret` is needed, configure it manually |
| Namespaces | `digitaltwins`, `portal` |

---

## Deploying

1. Replace the placeholder values (`example.com`, `example-gateway*`, `example-listener`, `keycloak.example.com`, `registry.example.com`, `gitlab.example.com`) with the values for your environment.
2. Create the secrets from the `*.yaml.example` template files, or provide them from HashiCorp Vault.
3. Apply the manifests, RBAC first:

```bash
kubectl apply -f manifests/digital-twin-services/services/common/manifests/
kubectl apply -R -f manifests/digital-twin-services/
kubectl apply -R -f manifests/portal/
```
