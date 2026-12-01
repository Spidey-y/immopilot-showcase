# Architecture

[← Back to README](../README.md)

ImmoPilot is a **modular monolith**: one NestJS API with a folder per domain, one Next.js dashboard and one Expo resident app. One instance serves one developer (promoteur), on that developer's own server or VPS.

## Deployment view

```mermaid
flowchart LR
  subgraph Client["Developer's server / VPS"]
    direction TB
    Proxy["Reverse proxy (TLS)"]
    Dash["Next.js dashboard<br/>(same-origin proxy)"]
    API["NestJS API"]
    DB[("PostgreSQL<br/>row-level security")]
    S3[("MinIO<br/>S3 storage")]
    Redis[("Redis<br/>jobs and events")]
    Proxy --> Dash --> API
    Proxy --> API
    API --> DB
    API --> S3
    API --> Redis
  end
  Staff["Staff"] --> Proxy
  Resident["Resident app<br/>(native or web)"] --> Proxy
  API -. push / SMS / email .-> Msg["Message gateways"]
```

Everything runs on the client's infrastructure. Data leaves only through the message channels the client configures.

## Strong points

- **Event-driven.** Domain events flow through a queue-backed event bus. Notifications, audit and other side effects subscribe to events, so modules stay decoupled.
- **Real-time.** Server-sent events push notifications to the dashboard, with no polling.
- **Async work.** Bulk and slow operations run as queued jobs with a status record, so requests return immediately.
- **Defence in depth.** Application-level permissions and database row-level security enforce the same scope independently.
- **Typed contract.** The API publishes an OpenAPI document, and the dashboard and app consume types generated from it.
- **Safe upgrades.** Every deploy is snapshotted, verified and rolled back automatically on failure.
- **Self-hosted by design.** One instance per client, containerised, deployed through Dokploy.
