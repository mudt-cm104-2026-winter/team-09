# Architecture

![Architecture of the stack](architecture.jpg)

Our stack has two services, started together with `docker compose up -d`.

## app
Our Movie Watchlist (FastAPI), built from our `Dockerfile` and named `ecemnazibisler/team-09:stage-2`. It is the only service with a published port: `8080:8000` sends port 8080 on the laptop to port 8000 in the container. `depends_on: [db]` starts the database container first, and `restart: on-failure` starts the app again if it crashes, for example when Postgres is not ready yet.

## db
The official `postgres:17` image. It publishes no port, so only the app can reach it. Its user, password and database name come from `.env`.

## How the app finds the database
`storage.py` reads `DATABASE_URL`, which points to `db:5432`. Compose puts both services on one network, where every service can be reached by its name. `localhost` would not work: inside the app container, localhost is the app container itself.

## Where the data lives
Postgres keeps its data in `/var/lib/postgresql/data`. That folder is the named volume `pgdata`, so the entries survive `docker compose down` and `up`. Only `docker compose down -v` deletes the volume, and with it all entries.

## Configuration
The password is only in `.env`, which is not committed. `.env.example` shows the variable names with placeholders.