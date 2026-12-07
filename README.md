# FRK-FED — Containerized Microservices

A deployment portfolio project demonstrating how separate PHP business services, authentication and a web frontend can be assembled with Docker Compose. A separate Kong gateway configuration is included.

## Architecture

```mermaid
flowchart LR
  U[Developer browser] --> F[Laravel frontend :8080]
  U --> A[Authentication :8004]
  U --> R[FRK :8003]
  U --> E[FED :8002]
  F --> M[(MySQL)]
  A --> M
  R --> M
  E --> M
  K[Kong separate stack] --> P[(PostgreSQL)]
```

The diagram shows configured host access and database dependencies, not verified application request routing. The gateway is defined in a separate Compose file; integration with the main network and upstream routes is not established by the root Compose file.

## Repository map

| Path | Responsibility |
| --- | --- |
| [docker-compose.yml](docker-compose.yml) | Main application and MySQL services |
| FED_Service, FRK_Service | Service build definitions |
| FRK-FED-Authentication-Service | Authentication build definition |
| FrontEnd-FRK | Frontend build definition |
| [Kong_API_Gateway](Kong_API_Gateway) | Gateway and separate database configuration |

## Local setup (development only)

Prerequisites: Git, Docker Engine/Desktop with Compose v2, access to the upstream source repositories referenced by the Dockerfiles, and available host ports.

1. Clone this repository and enter its directory.
2. Review all Dockerfiles and Compose configuration. Replace example credentials locally with unique development values; do not commit them. Check upstream repository access before building.
3. Run `docker compose config --quiet` to validate configuration.
4. Run `docker compose up --build -d` in an isolated local environment after completing configuration review.
5. Run `docker compose ps` and inspect service logs with `docker compose logs --tail=100`. Do not share logs containing confidential information.
6. Verify database initialization and any application-specific migrations using the upstream service documentation.
7. Stop with `docker compose down`. Do not delete volumes unless their data is disposable.

| Root stack | Host port |
| --- | --- |
| MySQL | 3306 |
| FED | 8002 |
| FRK | 8003 |
| Authentication | 8004 |
| Frontend | 8080 |

The gateway stack requires separate configuration review before startup. See its [existing documentation](Kong_API_Gateway/README.md).

## Portfolio demonstration

Show the Compose service topology, build process, container status, and an isolated test request. Explain how independent service builds and persistent storage support development workflows. Only claim end-to-end routing after testing it.

## Limitations and review checklist

- Development configuration only; do not expose the stack directly to the internet.
- Review secret handling, published ports, dependency versions and upstream access before use.
- Pin upstream revisions and image versions for reproducibility.
- Verify migrations, service readiness and gateway routing separately.

Documentation is based on static inspection of the root Compose file, gateway Compose file and FED Dockerfile. No build or runtime validation was performed.
