---
title: Running it for a team
description: What to set up before a team depends on a self-hosted Nijam instance. A managed database and bucket, backups, a safe copy of .env and the encryption key, and moving to a new machine.
sidebar:
  order: 6
---

The Compose file gets an instance running in minutes, with Postgres and object storage on the same
machine. Before a team relies on it, decide where the data lives and how you would get it back.

## What a failure costs

The API and the dashboard keep nothing on disk. Everything lives in Postgres and in the bucket.

| What happens                                | What you lose                                                                                                                                                  |
| ------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| A container crashes or is recreated         | Nothing. Every service restarts on its own, and the data sits in named volumes that outlive containers.                                                        |
| `docker compose down`, an upgrade, a reboot | Nothing. The volumes stay.                                                                                                                                     |
| `docker compose down -v`                    | Everything in the bundled `db` and `storage`. The `-v` deletes both volumes for good.                                                                          |
| The disk or the machine is lost             | With the bundled services, everything you have not backed up. With a managed database and bucket, nothing: start the containers anywhere with the same `.env`. |

## Use a managed database and bucket

This is the setup we recommend for a team. With Postgres and the bucket outside the machine, the
machine itself holds nothing, and the provider takes care of backups.

- **Postgres:** any Postgres 14 or newer, for example Amazon RDS, Google Cloud SQL, Azure Database for
  PostgreSQL, Neon or Supabase. Turn on the provider's automatic backups, and point-in-time recovery if
  it offers it.
- **Bucket:** AWS S3, Cloudflare R2, Google Cloud Storage, Azure Blob Storage or MinIO. See
  [Storage providers](/self-hosting/configuration/#storage-providers) for the variables and the CORS
  rule.

[Use your own Postgres or bucket](/self-hosting/deploy/#use-your-own-postgres-or-bucket) shows how to
take the bundled services out of the Compose file.

Choose before your team starts reporting. Changing `DATABASE_URL` or the bucket later does not move
existing data.

## Keep a copy of `.env`

`.env` holds what makes your data usable: the database and storage credentials, your single sign-on and
integration settings, and `SECRET_ENCRYPTION_KEY`. That key encrypts the two-factor authentication keys
and the Slack and GitLab tokens stored in Postgres. Restore a database without it and those secrets
cannot be read: people with two-factor authentication cannot finish signing in, and Slack and GitLab
have to be connected again.

Keep a copy of `.env` outside the server, in a password manager or your secret store, and update it
whenever you change the file.

## Back up the bundled services

If you keep the bundled `db` and `storage`, back up both, on a schedule, and copy the files off the
machine. Run these in the folder that holds your `docker-compose.yml`.

**Postgres** (accounts, organizations, projects, API keys, runs and test results):

```bash
docker compose exec -T db pg_dump -U nijam nijam > nijam-backup.sql
```

The user and the database name are the ones in your `DATABASE_URL`.

**Storage** (traces, screenshots, videos, avatars and logos):

```bash
docker run --rm --volumes-from "$(docker compose ps -q storage)" -v "$PWD":/backup \
  postgres:17 tar --xattrs --xattrs-include='*' -czf /backup/nijam-storage.tar.gz -C /data .
```

The storage server keeps each file's content type and checksum in extended attributes, and only an
archive that includes them restores cleanly. A plain copy, such as `docker compose cp` or `tar` without
those flags, brings the files back with the wrong content type. The command borrows the `postgres:17`
image because it has GNU tar and the Compose file already pulled it.

Take both backups at the same time. An artifact uploaded between the two is at worst missing from the
restore.

## Move to a new machine

To restore the bundled services from those two files, or to move the instance:

1. Install Docker, clone the [deploy repo](https://github.com/getnijam/nijam) at the release you ran,
   and copy your `.env` into it.
2. Start only the data services, and wait until `docker compose ps` shows `db` as healthy:

   ```bash
   docker compose up -d db storage
   ```

3. Restore Postgres:

   ```bash
   docker compose exec -T db psql -U nijam nijam < nijam-backup.sql
   ```

4. Restore the files:

   ```bash
   docker compose stop storage
   docker run --rm --volumes-from "$(docker compose ps -aq storage)" -v "$PWD":/backup \
     postgres:17 tar --xattrs --xattrs-include='*' -xzf /backup/nijam-storage.tar.gz -C /data
   ```

5. Start everything:

   ```bash
   docker compose up -d
   ```

Then point your domain at the new machine. If the images are newer than the backup, the API migrates
the database when it starts, as in an [upgrade](/self-hosting/upgrading/).

With a managed database and bucket, moving is only steps 1 and 5.

## Before your team starts

- [ ] Postgres is managed with backups on, or a scheduled `pg_dump` is copied off the machine.
- [ ] The bucket is managed, or a scheduled storage archive is copied off the machine.
- [ ] A copy of `.env`, with `SECRET_ENCRYPTION_KEY`, is kept outside the server.
- [ ] You have restored a backup once, on another machine or a throwaway Compose project.
- [ ] The default passwords in `.env` are changed: `POSTGRES_PASSWORD`, `S3_ACCESS_KEY_ID` and
      `S3_SECRET_ACCESS_KEY`.
- [ ] The dashboard and the API are served over HTTPS. See [Set your URLs](/self-hosting/deploy/#set-your-urls).
