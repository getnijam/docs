---
title: Configuration
description: The environment variables of a self-hosted Nijam instance. Required services, storage providers, email, the optional limits, the sign-up switch and single sign-on.
sidebar:
  order: 2
---

Every setting is an environment variable on the API. With the [deploy repo](/self-hosting/deploy/) they
live in the `.env` file next to `docker-compose.yml`, and `.env.example` there lists them with defaults
that fit the Compose file.

The API reads its environment once, at boot. After a change, run `docker compose up -d` to recreate the
container with the new values.

Limits are optional: leave one unset and that thing is not capped.

## Required

| Variable         | What it is                                                                                              |
| ---------------- | ------------------------------------------------------------------------------------------------------- |
| `DATABASE_URL`   | Connection string for any Postgres 14 or newer. The API creates and migrates its tables on every boot.  |
| `WEB_URL`        | Public origin of the dashboard, where people open Nijam in a browser.                                   |
| `API_PUBLIC_URL` | Public origin of the API, as browsers and CI reach it.                                                  |
| Storage          | `STORAGE_PROVIDER` (default `s3`) and that provider's variables. See [Storage providers](#storage-providers). |

```bash title=".env"
# Any Postgres 14 or newer. Migrations run on boot.
DATABASE_URL=postgres://nijam:<password>@db:5432/nijam

# Storage for traces, screenshots and videos: s3, gcs or azure.
STORAGE_PROVIDER=s3
S3_ENDPOINT=https://<your-s3-endpoint>
S3_BUCKET=nijam-artifacts
S3_ACCESS_KEY_ID=<key>
S3_SECRET_ACCESS_KEY=<secret>

# Where people open the dashboard, and where the API is reachable.
WEB_URL=https://nijam.example.com
API_PUBLIC_URL=https://api.nijam.example.com
```

`WEB_URL` and `API_PUBLIC_URL` are origins: scheme and host, no path, no trailing slash.
[Deploy](/self-hosting/deploy/#set-your-urls) explains what each one is used for.

Everything below is optional. Email delivery, Google and GitHub sign-in, Slack, the GitHub App, GitLab
and error monitoring each stay off until their variables are set.

## Storage providers

Set `STORAGE_PROVIDER` once for the whole instance. Every organization's artifacts go to the same bucket.

| `STORAGE_PROVIDER` | Works with                   | Variables                                                                                                                                                                                 |
| ------------------ | ---------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `s3` (default)     | AWS S3, Cloudflare R2, MinIO | `S3_ENDPOINT`<br>`S3_BUCKET`<br>`S3_REGION` (default `auto`)<br>`S3_ACCESS_KEY_ID`<br>`S3_SECRET_ACCESS_KEY`<br>`S3_PUBLIC_ENDPOINT` (optional)<br>`S3_FORCE_PATH_STYLE` (default `true`) |
| `gcs`              | Google Cloud Storage         | `GCS_BUCKET`<br>`GCS_CLIENT_EMAIL`<br>`GCS_PRIVATE_KEY`<br>`GCS_PROJECT_ID` (optional)                                                                                                    |
| `azure`            | Azure Blob Storage           | `AZURE_STORAGE_ACCOUNT`<br>`AZURE_STORAGE_KEY`<br>`AZURE_STORAGE_CONTAINER`                                                                                                               |

- **`STORAGE_PREFIX`** is optional for all three. It puts every object under that key prefix, for a
  bucket shared with other applications.
- **`S3_ENDPOINT`** is your provider's S3 endpoint. On AWS S3, leave it unset and set `S3_REGION` to the
  bucket's region.
- **`S3_PUBLIC_ENDPOINT`** is the address browsers use for download links, when it differs from the
  address the API uses. With the bundled storage inside Compose the API uses `http://storage:9000` and a browser uses
  `http://localhost:9000`.
- **`S3_FORCE_PATH_STYLE`** turns on path-style addressing (`endpoint/bucket/key`). The default `true`
  is what R2 and MinIO need. Set `false` for virtual-hosted buckets on AWS S3.
- **An unknown provider or a missing variable stops the API at boot**, not on the first upload.
- The older `R2_*` names are still read when the matching `S3_*` variable is unset.

The credentials need to create, read, list and delete objects in the bucket.

### Bucket CORS

The dashboard and the Playwright trace viewer read artifacts from the bucket in the browser, so the
bucket has to allow cross-origin `GET` requests from two origins:

- your `WEB_URL`
- `https://trace.playwright.dev`

On boot the API tries to set this rule on the bucket itself. That is best effort: if the credentials may
not change the bucket's CORS settings, the API still starts, and traces do not open until you add the
rule at your provider.

## Email

Nijam sends email for three things: email verification, password reset and invitations. The first match
decides how:

| Order | When                    | What happens                                                                 |
| ----- | ----------------------- | ---------------------------------------------------------------------------- |
| 1     | `SMTP_HOST` is set      | Email is sent over SMTP. Any mail server or email provider works.            |
| 2     | `RESEND_API_KEY` is set | Email is sent through the [Resend](https://resend.com) HTTP API.             |
| 3     | Neither is set          | Nothing is sent. The email's link is printed in the API log.                 |

SMTP is the standard way. The HTTP option exists because some hosting platforms block outbound SMTP on
their smaller plans: if the API log shows connection timeouts when it sends email, that is the usual
cause.

| Variable                        | Default                          | What it does                                                                                              |
| ------------------------------- | -------------------------------- | --------------------------------------------------------------------------------------------------------- |
| `EMAIL_FROM`                    | -                                | The sender, for example `Nijam <nijam@example.com>`. Required with either mailer. There is no default sender. |
| `SMTP_HOST`                     | -                                | SMTP server host.                                                                                         |
| `SMTP_PORT`                     | `587`                            | SMTP server port.                                                                                         |
| `SMTP_USER`<br>`SMTP_PASSWORD`  | -                                | Set both, or neither for a server without authentication.                                                 |
| `SMTP_SECURE`                   | `true` on port `465`, else `false` | `true` uses TLS from the start of the connection. `false` starts plain and upgrades with STARTTLS.      |

Half a setup, such as `SMTP_HOST` or `RESEND_API_KEY` without `EMAIL_FROM`, stops the API at boot.

With no mailer, read the links with `docker compose logs api`. Each unsent email is one log line with
the event `email.not_sent` and the link. The line leaves out the recipient's address. That works for the
operator and for nobody else: a person you invite cannot read your log, so set up a mailer before you
invite people.

## Limits

| Variable              | Default             | What it does                                                                                                                                                                              |
| --------------------- | ------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `MAX_TESTS_PER_MONTH` | Unset, no limit     | Test results one organization may report per monthly cycle. Past it, the API answers `402 USAGE_LIMIT_REACHED` and reporters stop sending. Your CI run is never failed.                    |
| `MAX_ORGS_PER_USER`   | Unset, no limit     | Organizations one account may create. Joining an organization by invitation is never limited.                                                                                             |
| `SIGNUP_DISABLED`     | Unset, sign-up open | Set to `true` and nobody can register on their own. Accounts then come from an invitation or from single sign-on. The first account on a new instance can always be created.               |

The two limits take a positive integer, and `SIGNUP_DISABLED` takes `true` or `false`. Any other value
stops the API at boot, so a typo cannot turn a limited instance into an unlimited one.

There is no member limit and no variable for one. An organization can have any number of members.

:::note[What nijam.dev sets]
nijam.dev runs with `MAX_TESTS_PER_MONTH=1000` and `MAX_ORGS_PER_USER=1`, keeps sign-up open, and leaves
the single sign-on variables unset. It is otherwise the same API as your instance. See
[Hosted sandbox limits](/self-hosting/hosted-sandbox/).
:::

### How the monthly cycle counts

- **The cycle follows the organization.** It starts on the day of the month the organization was
  created and resets at midnight UTC. An organization created on the 15th resets on the 15th of every
  month. In a shorter month the reset moves to that month's last day: an organization created on
  January 31 resets on the last day of February, then on March 31.
- **One test result is one reported attempt.** Retries and shards count. Playwright, pytest and Vitest
  count the same.
- **The batch that crosses the limit is stored in full.** The check runs before each batch of results is
  stored, and the next batch is refused. A batch is never cut in the middle, which is why a count can
  end above the limit, for example 1,012 of 1,000.
- **Past the limit nothing is recorded.** The reporter logs the limit once, stops sending for the rest of
  the run, and leaves the exit code of your test run alone. Results it did not send are not sent later.
  Reporting resumes when the cycle resets.
- **A change applies after a restart**, from the next request. Lowering a limit never deletes data.

`MAX_ORGS_PER_USER` counts the organizations an account has created, not the ones it belongs to. At the
limit, creating another one is refused with `403 ORG_LIMIT_REACHED`. Lowering it blocks new
organizations only: existing ones stay and keep working.

### Turning sign-up off

Most self-hosted instances are private to one company. With sign-up open, anyone who finds the URL can
create an account. `SIGNUP_DISABLED=true` closes that:

| Way in                   | With `SIGNUP_DISABLED=true`                                                                                                      |
| ------------------------ | -------------------------------------------------------------------------------------------------------------------------------- |
| The sign-up form         | Refused, unless the person arrives from an invitation that is pending, not expired, and addressed to the same email.              |
| Google or GitHub sign-in | Signs in existing accounts. Creates an account only for an email that holds a pending invitation. Nobody else gets in.            |
| Single sign-on           | Unchanged. A first sign-in through the provider still creates the account.                                                        |

- **The first account can always be created.** While the instance has no accounts at all, the sign-up
  form works even with the switch on, so you can put the final `.env` in place before the first boot.
  Whoever reaches the form first gets that account:
  [create yours right after the first boot](/self-hosting/deploy/#create-the-first-account).
- **An invitation is the only way in without single sign-on.** Inviting is unchanged: an organization
  admin adds an email under **Org settings → Users**, and the invited person signs up from the link in
  the invitation. Without a [mailer](#email) that link is only in the API log.
- **Single sign-on stays open.** Anyone your identity provider lets in still gets an account on their
  first sign-in. On an instance with both, the provider decides who gets an account, and invitations (or
  [`SSO_AUTO_JOIN_ORG_ID`](/self-hosting/single-sign-on/#add-people-to-an-organization-automatically))
  decide which organization they join.
- **Nothing existing changes.** Sign-in, password reset and open sessions are untouched. Turning the
  switch on never removes an account.

Someone who tries to register anyway sees: "Sign-up is turned off on this instance. Ask an admin of your
organization to invite you."

## Single sign-on

Set the first three variables to turn on OIDC sign-in for the whole instance, then register
`{API_PUBLIC_URL}/v1/auth/sso/callback` as the redirect URI at your identity provider. There is no
settings page for this and no domain to verify.

:::caution
Nijam trusts the issuer completely. Everyone it signs in is let in, under the email it reports, and
there is no list of allowed domains. Use an issuer that only your own people can sign in to, such as
your company's Okta org or Entra ID tenant. A shared issuer like `https://accounts.google.com`, or a
tenant with open sign-up, lets anyone in.
:::

| Variable                                | Required | What it does                                                                                                                                                                             |
| --------------------------------------- | -------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `SSO_ISSUER_URL`                        | Yes      | Your provider's OIDC issuer. Endpoints are discovered from it, so Okta, Entra ID and Keycloak are all set up the same way.                                                               |
| `SSO_CLIENT_ID`<br>`SSO_CLIENT_SECRET`  | Yes      | The credentials of the app you created at your provider.                                                                                                                                 |
| `SSO_ENFORCED`                          | No       | Set to `true` to turn off password sign-in and Google and GitHub sign-in.                                                                                                                |
| `SSO_AUTO_JOIN_ORG_ID`                  | No       | The ID of one organization, shown in its settings under General. Each person is added to it as a member, once, the next time they sign in through the provider. Unset, people need an invitation. |
| `SSO_PROVIDER_NAME`                     | No       | Names the button, for example "Continue with Okta". The default is "Continue with SSO".                                                                                                  |

[Single sign-on](/self-hosting/single-sign-on/) has the setup steps, the rules for enforcement and
auto-join, and what removing someone does. Single sign-on exists only on instances you run: nijam.dev
leaves these variables unset.

## Optional integrations

Each feature stays off until its variables are set. The rest of the instance is unaffected.

Slack, GitHub checks and GitLab each need an app you register at the provider.
[Integrations setup](/self-hosting/integrations/) walks through all three.

| Feature                                        | Variables                                                                                   | Register at the provider                                                                                                                                                         |
| ---------------------------------------------- | ------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Google sign-in                                 | `GOOGLE_OAUTH_CLIENT_ID`<br>`GOOGLE_OAUTH_CLIENT_SECRET`<br>`OAUTH_STATE_SECRET`            | A Google OAuth client. Redirect URI `{API_PUBLIC_URL}/v1/auth/oauth/google/callback`.                                                                                            |
| GitHub sign-in                                 | `GITHUB_OAUTH_CLIENT_ID`<br>`GITHUB_OAUTH_CLIENT_SECRET`<br>`OAUTH_STATE_SECRET`            | A GitHub OAuth app. Callback URL `{API_PUBLIC_URL}/v1/auth/oauth/github/callback`.                                                                                               |
| [Slack](/integrations/slack/)                  | `SLACK_CLIENT_ID`<br>`SLACK_CLIENT_SECRET`<br>`SECRET_ENCRYPTION_KEY`                       | A Slack app with the bot scopes `chat:write`, `chat:write.public`, `channels:read`, `groups:read`, `team:read`. Redirect URL `{API_PUBLIC_URL}/v1/integrations/slack/callback`.  |
| [GitHub](/integrations/github/) checks         | `GITHUB_APP_ID`<br>`GITHUB_APP_SLUG`<br>`GITHUB_APP_PRIVATE_KEY`                            | A GitHub App with Checks (read and write), Pull requests (read and write) and Metadata (read). Setup URL `{API_PUBLIC_URL}/v1/integrations/github/setup`, with "Redirect on update" on. No webhook. |
| [GitLab](/integrations/gitlab/)                | `GITLAB_CLIENT_ID`<br>`GITLAB_CLIENT_SECRET`<br>`SECRET_ENCRYPTION_KEY`                     | A GitLab OAuth application with the `api` scope. Redirect URI `{API_PUBLIC_URL}/v1/integrations/gitlab/callback`.                                                                |
| Error monitoring                               | `SENTRY_DSN`<br>`SENTRY_TRACES_SAMPLE_RATE` (default `0.1`)<br>`SENTRY_RELEASE` (optional)  | A DSN from Sentry or a Sentry-compatible service. Unset, nothing is sent.                                                                                                        |
| Log export                                     | `OTEL_EXPORTER_OTLP_LOGS_ENDPOINT`<br>`OTEL_EXPORTER_OTLP_LOGS_HEADERS`                     | An OpenTelemetry (OTLP) logs endpoint and its auth header.                                                                                                                       |

- **`OAUTH_STATE_SECRET`** is any long random string. Google and GitHub sign-in share it.
- **GitHub sign-in and GitHub checks are two registrations**: an OAuth app for signing in, and a GitHub
  App for posting checks and comments on pull requests.
- **`GITHUB_APP_SLUG`** is the app's URL name. **`GITHUB_APP_PRIVATE_KEY`** is the PEM key. Paste the
  full key: literal `\n` escapes are accepted, which helps in a single-line `.env` value.
- **Logs** always go to the container's standard output as JSON, with or without an export endpoint.
  `LOG_LEVEL` sets the level: `trace`, `debug`, `info` (default), `warn`, `error` or `fatal`.

### Encryption key

`SECRET_ENCRYPTION_KEY` is a 32-byte key, base64 encoded. The API uses it to encrypt the secrets it has
to store and read back (two-factor authentication keys, Slack and GitLab tokens) and the state of a
single sign-on sign-in. Set it before anyone uses one of those features. Generate one with:

```bash
openssl rand -base64 32
```

Keep the key stable. Changing it makes the stored secrets unreadable.

## The web app

The dashboard image has one setting. It reads `API_PUBLIC_URL` when it starts, so the same image works
on any domain without a rebuild.

`VITE_NIJAM_CLOUD=true` is a build-time flag that is set only on the nijam.dev build. It turns on the
marketing site, the compare pages, the legal pages and the "deploy your own" prompts. The published
image is built without it: `/` goes to sign-in and the logo reads "Nijam". There is nothing to set.
