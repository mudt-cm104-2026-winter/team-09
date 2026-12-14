# Configuration

## Why is the password only in .env?

Our repository on GitHub and our image on Docker Hub are public. If the password were in compose.yaml or in the image, everybody could read it. That is why compose.yaml only says `${POSTGRES_PASSWORD}`, and the real value is in `.env`. `.env` is in `.gitignore` and in `.dockerignore`, so it never goes to GitHub or into the image.

## What is .env.example for?

`.env.example` has the same variable names as `.env`, but with placeholder values. It is in Git. After a fresh clone, we run `cp .env.example .env` and put a real password into `.env`. Then `docker compose up -d` starts everything.

## Which characters can the password have?

Only letters, digits and `-`. The password is part of the `DATABASE_URL` in compose.yaml, and other characters like `@` or `/` would break the URL.

## Why does an old volume keep the old password?

Postgres sets the user and the password only the first time, when its volume is empty. If we change the password in `.env` later, the old volume still has the old one, and the app gets "password authentication failed". Then we need `docker compose down -v` to remove the volume, or we clone into a new folder.
