---
title: Upgrading
description: Upgrade a self-hosted Nijam instance. Back up Postgres, update the deploy repo, pull the new images and restart. Migrations run on boot.
sidebar:
  order: 7
---

An upgrade is three commands. The API migrates the database by itself when it starts, so back up Postgres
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

## 2. Update, pull and restart

Run these in your clone of the [deploy repo](https://github.com/getnijam/nijam), the folder that holds
`docker-compose.yml`:

```bash
git pull
docker compose pull
docker compose up -d
```

`docker-compose.yml` names the release your instance runs, for both images. `git pull` moves it to the
newest release, along with any change that release needs in the Compose file, so until you pull, your
instance stays on the release it runs. Afterwards, compare `.env.example` with your `.env` for new
settings.

- If `NIJAM_VERSION` is set in your `.env`, it overrides the Compose file: change it to the new version
  or remove it.
- If you edited `docker-compose.yml`, for example to use your own Postgres, commit your edits in your
  clone first, so `git pull` can merge the release's changes into them.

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
start the images you ran before: set `NIJAM_VERSION` in `.env` to that version, then run
`docker compose up -d`. Results reported after the backup are lost.

## Reporters

The reporters are separate packages with their own versions: `@nijam/pw-reporter`, `pytest-nijam` and
`@nijam/vitest-reporter`. Upgrading the instance does not change them. Update them in your test projects
the way you update any other dependency.

## Release notes

- Releases of the deploy repo are listed at
  [github.com/getnijam/nijam/releases](https://github.com/getnijam/nijam/releases).
- After an upgrade, product changes are listed under **What's new** in the dashboard's top bar.
