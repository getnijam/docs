---
title: Integrations setup
description: Register your own Slack app, GitHub App and GitLab application for a self-hosted Nijam instance, set their environment variables and connect them from the dashboard.
sidebar:
  order: 5
---

Slack notifications, GitHub pull request checks and GitLab merge request statuses each work through an
app registered at the provider. An instance you run needs **its own** registrations. The provider sends
people back to your API's address, and the app's secret lives in your `.env`, so the apps behind
nijam.dev cannot be reused.

Until an integration's variables are set, the dashboard's **Integrations** page shows it as
**Not configured on this instance**. The three are independent: set up only the ones you use.

This page is for the person who runs the instance. Once an integration is configured, an organization
admin connects it from the dashboard, as described in [Slack](/integrations/slack/),
[GitHub](/integrations/github/) and [GitLab](/integrations/gitlab/).

## Before you start

- You can edit the instance's `.env` and restart it. See [Configuration](/self-hosting/configuration/).
- `API_PUBLIC_URL` is the API's public origin. Every URL you register below starts with it, so settle
  your domain first. If the address changes later, change the URL at each provider too.
- For Slack and GitLab, [`SECRET_ENCRYPTION_KEY`](/self-hosting/configuration/#encryption-key) is set.
  Their tokens are stored encrypted with it, and both stay off without it even when their other
  variables are set. GitHub does not need it.

| Integration       | You register                | Variables                                                     |
| ----------------- | --------------------------- | ------------------------------------------------------------- |
| [Slack](#slack)   | A Slack app                 | `SLACK_CLIENT_ID`<br>`SLACK_CLIENT_SECRET`                    |
| [GitHub](#github) | A GitHub App                | `GITHUB_APP_ID`<br>`GITHUB_APP_SLUG`<br>`GITHUB_APP_PRIVATE_KEY` |
| [GitLab](#gitlab) | A GitLab OAuth application  | `GITLAB_CLIENT_ID`<br>`GITLAB_CLIENT_SECRET`                  |

The examples below use `https://api.nijam.example.com` as `API_PUBLIC_URL`. Use your own address.

## Slack

:::note[Slack needs HTTPS]
Slack only accepts redirect URLs that use HTTPS. An instance on plain `http://localhost` cannot connect
Slack: put the API on a domain with TLS first.
:::

### 1. Create the Slack app

The quickest way is to create the app from Nijam's app manifest, which sets the redirect URL and the
scopes for you:

- **From the dashboard.** Sign in as an organization admin and open **Integrations**, then
  **Slack**. While Slack is not configured, the page has a **Create the Slack app on Slack** button
  that opens Slack's **Create an app** dialog with the manifest for your instance. The button stays
  disabled until `API_PUBLIC_URL` uses HTTPS. The dashboard only builds the link: it stores nothing,
  and the app's credentials still go in `.env`.
- **From the manifest.** Open [api.slack.com/apps](https://api.slack.com/apps), choose
  **Create New App**, then **From a manifest**, pick the workspace that will own the app and paste
  this, with your own address in `redirect_urls`:

  ```yaml
  display_information:
    name: Nijam
    description: Posts test run summaries from Nijam to your Slack channels.
  features:
    bot_user:
      display_name: Nijam
      always_online: false
  oauth_config:
    redirect_urls:
      - https://api.nijam.example.com/v1/integrations/slack/callback
    scopes:
      bot:
        - chat:write
        - chat:write.public
        - channels:read
        - groups:read
        - team:read
  settings:
    org_deploy_enabled: false
    socket_mode_enabled: false
    token_rotation_enabled: false
  ```

  Slack also opens this from a link: `https://api.slack.com/apps?new_app=1&manifest_yaml=` followed by
  the manifest, URL-encoded. See Slack's
  [app manifest guide](https://docs.slack.dev/app-manifests/configuring-apps-with-app-manifests).

Either way, create the app, then continue at step 4 below. To set it up by hand instead, follow every
step:

1. Open [api.slack.com/apps](https://api.slack.com/apps) and choose **Create New App**, then
   **From scratch**. Name it (for example "Nijam") and pick the workspace that will own it.
2. Open **OAuth & Permissions**. Under **Redirect URLs**, add:

   ```
   https://api.nijam.example.com/v1/integrations/slack/callback
   ```

3. On the same page, under **Scopes**, add these **Bot Token Scopes**:

   | Scope               | What it allows                                              |
   | ------------------- | ----------------------------------------------------------- |
   | `chat:write`        | Post messages as the app. This is how run summaries arrive. |
   | `chat:write.public` | Post to public channels the app has not been invited to.    |
   | `channels:read`     | See the list of public channels, for the channel picker.    |
   | `groups:read`       | See the private channels the app has been added to.         |
   | `team:read`         | Read the workspace's name and icon.                         |

   Nijam posts messages and reads the channel list. It cannot read conversations.

4. Open **Basic Information** and copy the **Client ID** and the **Client Secret** from
   **App Credentials**.

A Slack app can be installed only on the workspace that owns it. If your team's Slack workspace is a
different one, or several workspaces will connect, open **Manage Distribution** and activate public
distribution.

### 2. Set the variables

```bash title=".env"
SLACK_CLIENT_ID=<client-id>
SLACK_CLIENT_SECRET=<client-secret>
```

[Apply the change](#apply-the-change), then connect a workspace as described in
[Slack](/integrations/slack/#connect-a-workspace).

## GitHub

Posting checks and comments on pull requests uses a **GitHub App**. This is a separate registration
from [GitHub sign-in](/self-hosting/configuration/#optional-integrations), which uses an OAuth app.

### 1. Register the GitHub App

1. Open GitHub's **New GitHub App** form. GitHub can fill it in from a link, so pick one of these:
   - **From the dashboard.** Sign in as an organization admin and open **Integrations**, then
     **GitHub**. While GitHub is not configured, the page has a **Register the GitHub App on GitHub**
     button that opens the form filled in with your instance's addresses. To have a GitHub
     organization own the app, type its name in **GitHub organization** first. The dashboard only
     builds the link: it stores nothing, and the app's credentials still go in `.env`.
   - **From a link you build.** Put your own values in place of `<app-name>` (write spaces as `+`),
     `<WEB_URL>` and `<API_PUBLIC_URL>`:

     ```text
     https://github.com/settings/apps/new?name=<app-name>&description=Posts+a+check+and+a+test+results+comment+on+pull+requests+whose+tests+report+to+Nijam.&url=<WEB_URL>&setup_url=<API_PUBLIC_URL>/v1/integrations/github/setup&setup_on_update=true&request_oauth_on_install=false&public=false&webhook_active=false&checks=write&pull_requests=write&metadata=read
     ```

     For an organization, start the link with
     `https://github.com/organizations/<organization>/settings/apps/new` instead. GitHub lists
     these parameters in
     [Registering a GitHub App using URL parameters](https://docs.github.com/en/apps/sharing-github-apps/registering-a-github-app-using-url-parameters).
   - **By hand.** On GitHub, open **Settings**, then **Developer settings**, then **GitHub Apps**,
     and choose **New GitHub App**. To have an organization own the app, start from that
     organization's **Settings** instead.
2. Fill in the form, or check it if a link filled it in:

   | Field                                   | Value                                                                                   |
   | --------------------------------------- | --------------------------------------------------------------------------------------- |
   | **GitHub App name**                     | Any free name of up to 34 characters, for example "Nijam for Example Inc".              |
   | **Homepage URL**                        | Your dashboard's address, the value of `WEB_URL`.                                       |
   | **Setup URL**                           | `https://api.nijam.example.com/v1/integrations/github/setup`                            |
   | **Redirect on update**                  | Selected.                                                                               |
   | **Request user authorization (OAuth) during installation** | Not selected. GitHub hides the Setup URL when it is.                 |
   | **Webhook**                             | Deselect **Active**. Nijam does not receive webhooks.                                   |
   | **Repository permissions**              | **Checks**: Read and write. **Pull requests**: Read and write. **Metadata**: Read-only. |
   | **Where can this GitHub App be installed?** | **Only on this account** if the repositories belong to the account that owns the app. Otherwise **Any account**. |

   Leave every other permission at "No access". Nijam never reads repository contents, so do not grant
   **Contents**.

3. Create the app. Its page shows the **App ID**, and its public link has the form
   `https://github.com/apps/<slug>`. Note both.
4. In the app's settings, generate a private key. GitHub downloads it as a `.pem` file. GitHub's guide
   to [managing private keys](https://docs.github.com/en/apps/creating-github-apps/authenticating-with-a-github-app/managing-private-keys-for-github-apps)
   shows where.

### 2. Set the variables

`GITHUB_APP_SLUG` is the last part of the app's public link. `GITHUB_APP_PRIVATE_KEY` is the whole
contents of the `.pem` file on one line, with `\n` where the line breaks were. This command prints it
in that form:

```bash
awk 'NF { printf "%s\\n", $0 }' your-app.private-key.pem
```

```bash title=".env"
GITHUB_APP_ID=123456
GITHUB_APP_SLUG=nijam-for-example-inc
GITHUB_APP_PRIVATE_KEY=-----BEGIN RSA PRIVATE KEY-----\nMIIE...\n-----END RSA PRIVATE KEY-----\n
```

[Apply the change](#apply-the-change), then install the app from the dashboard as described in
[GitHub](/integrations/github/#connect-github).

## GitLab

Nijam posts to **gitlab.com**. A self-managed GitLab server is not supported.

### 1. Create the GitLab application

1. On gitlab.com, select your avatar, then **Edit profile**, then **Access**, then **Applications**,
   and choose **Add new application**. To have a group own the application, use the group's
   **Settings**, then **Applications** instead.
2. Fill in the form:

   | Field            | Value                                                           |
   | ---------------- | --------------------------------------------------------------- |
   | **Name**         | For example "Nijam".                                            |
   | **Redirect URI** | `https://api.nijam.example.com/v1/integrations/gitlab/callback` |
   | **Confidential** | Selected, which is the default.                                 |
   | **Scopes**       | `api`                                                           |

   `api` is the only GitLab scope that can write a commit status or a merge request note.
   [What the connection grants](/integrations/gitlab/#what-the-connection-grants) explains what that
   means for the person who connects.

3. Save, then copy the **Application ID** and the **Secret**. Copy the secret right away: GitLab shows
   it only just after the application is created. If you lose it, **Renew secret** issues a new one.

### 2. Set the variables

```bash title=".env"
GITLAB_CLIENT_ID=<application-id>
GITLAB_CLIENT_SECRET=<secret>
```

[Apply the change](#apply-the-change), then connect as described in
[GitLab](/integrations/gitlab/#connect-gitlab).

## Apply the change

Run this in the folder that holds your `docker-compose.yml`:

```bash
docker compose up -d
```

`docker compose restart` is not enough: it restarts the containers with their old settings.

Then open **Integrations** in the dashboard. A configured integration shows its connect button in place
of **Not configured on this instance**.

## If it does not work

| What you see                                                        | What to check                                                                                                                                  |
| ------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| Still **Not configured on this instance**                           | Every variable of that integration is set and spelled as above, and you ran `docker compose up -d`. For Slack and GitLab, `SECRET_ENCRYPTION_KEY` is set too. |
| The provider rejects the redirect URL when you connect              | The URL registered at the provider starts with your `API_PUBLIC_URL` exactly: same scheme, host and port.                                      |
| After installing the GitHub App you stay on GitHub                  | The **Setup URL** is set on the GitHub App.                                                                                                    |
| GitHub is configured but connecting or posting fails                | `GITHUB_APP_PRIVATE_KEY` holds the whole key, including the `BEGIN` and `END` lines, on a single line.                                         |
| Slack refuses to install on your workspace                          | The app belongs to another workspace. Activate public distribution on the Slack app.                                                           |
