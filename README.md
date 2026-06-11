# ERPNext All-in-One Stack

Docker Compose setup that provisions **ERPNext v16** along with **Node-RED**, **Metabase**, and **Appsmith** in a single command.

## Services

| Service | Port | Purpose |
|---|---|---|
| **ERPNext Frontend** | `8080` | ERPNext web UI (user: `Administrator`, pass: `admin`) |
| **ERPNext Backend** | — | Gunicorn app server |
| **ERPNext Websocket** | — | Socket.IO server |
| **MariaDB** | `3307` | ERPNext database |
| **MySQL 8** | `3308` | General-purpose database |
| **Redis** | — | Cache & queue |
| **Node-RED** | `1880` | Low-code flow editor |
| **Metabase** | `3000` | Business analytics |
| **Appsmith** | `8090` | Low-code app builder |
| **Landing Page** | `8081` | App launcher with icons for all services |

## Prerequisites

- [Docker](https://docs.docker.com/get-docker/)
- [Docker Compose v2](https://docs.docker.com/compose/)

## Usage

```sh
docker compose -f pwd.yml up -d
```

Wait a couple of minutes for the site to be created (check `create-site` container logs with `docker logs -f`).

Once ready, open **http://localhost:8081** for the landing page with clickable icons for all apps, or access each service directly at the ports listed above.

## Volumes

Persistent data is stored in named Docker volumes:

- `db-data` — MariaDB data
- `mysql-data` — MySQL 8 data
- `redis-queue-data` — Redis queue data
- `sites` — Frappe bench sites
- `logs` — Frappe bench logs
- `nodered-data` — Node-RED flows
- `metabase-data` — Metabase data
- `appsmith-data` — Appsmith data
