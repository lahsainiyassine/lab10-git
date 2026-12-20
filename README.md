# Lab 10 Git : Docker Compose — Déploiement d'une application multi-conteneurs

Dépôt : `https://github.com/lahsainiyassine/lab10-git`

Architecture multi-conteneurs (`web` Node.js/Express, `api` Python Flask `/`, `/data`, `/hello`, et `db` PostgreSQL 15 avec volume `pgdata` sur réseau bridge `appnet`) orchestrée via `docker-compose.yml`.

## Commandes principales

```bash
docker compose config --services
docker compose up --build -d
docker compose up -d --scale web=3
```

## Captures d'écran d'exécution

### 1. Service `web` Node.js/Express exécuté en live sur le port `8080`
![Service `web` Node.js/Express exécuté en live sur le port `8080`](screenshots/01-service-web-live-8080.png)

### 2. Validation `docker compose config --services` et définition YAML
![Validation `docker compose config --services` et définition YAML](screenshots/02-docker-compose-validation.png)

### 3. Service API Flask connecté à PostgreSQL (`db:5432`)
![Service API Flask connecté à PostgreSQL (`db:5432`)](screenshots/03-api-flask-postgresql.png)
