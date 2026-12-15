# Operations

How to start, check, stop and reset our stack. The stack has two services: `app` (our Movie Watchlist) and `db` (Postgres).

## Start it

```bash
cp .env.example .env
docker compose up -d
```

`.env` holds the database password, so it is not in Git. That is why we copy it from `.env.example`. `docker compose up -d` starts app and db with one command, in the background. Then open http://localhost:8080.

## Look at it

```bash
docker compose ps -a
```

Shows which containers are running and which have stopped. Without `-a`, stopped containers are not shown.

## Look at the logs

```bash
docker compose logs app
docker compose logs db
```

When the page does not open, we look at the logs to see the error.

## Stop one service

```bash
docker compose stop db
docker compose ps -a
docker compose logs app
docker compose start db
```

`docker compose stop db` stops only the database, the app keeps running. In the browser we get an error page, because the app cannot reach the database. `docker compose ps -a` shows db as stopped ("Exited"), without `-a` it would not be in the list. `docker compose logs app` shows the error that the app cannot connect to db. `docker compose start db` starts the database again, and the movies are still there, because the data is in the volume.

## Stop it

```bash
docker compose down
```

Stops and removes the containers. The movies are not lost, because the data is in the volume. After `docker compose up -d` they are there again.

## Reset it

```bash
docker compose down -v
```

`-v` also removes the volume. All movies are gone, and the database starts from zero. We use it when we want to start fresh. We also need it after we change the password in `.env`: the old volume still has the old password, so the app would get "password authentication failed".