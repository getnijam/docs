---
title: Upgrading
description: Upgrade a self-hosted Nijam instance. Back up Postgres, pull the new images and restart. Migrations run on boot.
sidebar:
  order: 7
---

An upgrade is two commands. The API migrates the database by itself when it starts, so back up Postgres
before you run them.

## 1. Back up Postgres

Postgres holds everything except the artifact files: accounts, organizations, projects, API keys, runs
and test results. A migration changes it in place.

With the bundled `db` service:

```bash
docker compose exec -T db pg_dump -U nijam nijam > nijam-backup.sql
```

The user and the database name are the ones in your `DATABASE_URL`. If you use your own Postgres, take
the backup the way you normally do for that server: a snapshot, or `pg_dump` against the same
connection string.

Traces, screenshots and videos live in the bucket, not in Postgres. This backup does not include them:
[Running it for a team](/self-hosting/running-for-a-team/#back-up-the-bundled-services) shows how to
back up the bundled storage too.

## 2. Pull and restart

Run these in the folder that holds your `docker-compose.yml`:

```bash
docker compose pull
docker compose up -d
```

`docker compose pull` fetches the image versions your `docker-compose.yml` names. If your copy pins a
version, change it first. To pick up changes to the Compose file or to `.env.example`, update your
clone of the [deploy repo](https://github.com/getnijam/nijam) with `git pull` and compare
`.env.example` with your `.env`.

## 3. Check that it came up

The API applies database migrations on every boot. There is no migration command to run: the new API
container migrates the database, then starts serving.

```bash
docker compose ps
docker compose logs api
curl http://localhost:8787/health
```

The last command answers `{"status":"ok"}` once the API is serving.

If the API does not start, the log has the reason. A setting the new version cannot use stops the API at
boot instead of being ignored.

## Going back

Migrations only move forward. To return to the version you had, restore the backup from step 1 and
start the images you ran before. Results reported after the backup are lost.

## Reporters

The reporters are separate packages with their own versions: `@nijam/pw-reporter`, `pytest-nijam` and
`@nijam/vitest-reporter`. Upgrading the instance does not change them. Update them in your test projects
the way you update any other dependency.

## Release notes

- Releases of the deploy repo are listed at
  [github.com/getnijam/nijam/releases](https://github.com/getnijam/nijam/releases).
- After an upgrade, product changes are listed under **What's new** in the dashboard's top bar.
