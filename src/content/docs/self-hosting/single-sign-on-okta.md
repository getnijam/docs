---
title: Single sign-on with Okta
description: Step-by-step Okta setup for single sign-on on a self-hosted Nijam instance, with the Okta-specific gotchas. App type, issuer URL, Federation Broker Mode and the dashboard tile.
sidebar:
  order: 4
---

This is the Okta walkthrough for [single sign-on](/self-hosting/single-sign-on/): the exact screens,
plus the Okta quirks that trip people up. Enforcement, auto-join and removing people are covered on
the main page.

:::caution
Nijam lets in everyone your Okta org signs in to this app, under the email Okta reports. Who that is
depends on who you assign the app to in [step 4](#4-assign-users-the-federation-broker-mode-gotcha).
Read the [trust rule](/self-hosting/single-sign-on/) first.
:::

Single sign-on exists only on instances you run. The examples below use `https://api.nijam.example.com`
as the instance's `API_PUBLIC_URL`: replace it with yours.

## 1. Create the OIDC app

In the **Okta Admin Console**: **Applications → Create App Integration**.

1. Choose **OIDC - OpenID Connect**, then **Web Application**. A web application is a confidential,
   server-side client that gets a **client secret**. Do not pick _Single-Page Application_ or _Native_:
   those are public clients with no secret, and Nijam needs the secret.
2. **Grant type:** leave **Authorization Code** checked. You can leave **Refresh Token** unchecked:
   Nijam reads the profile once and creates its own session, so it never refreshes Okta tokens. Leave
   **DPoP** unchecked.
3. **Sign-in redirect URIs:** `{API_PUBLIC_URL}/v1/auth/sso/callback`, for example
   `https://api.nijam.example.com/v1/auth/sso/callback`.
4. **Sign-out redirect URIs:** leave blank. Nijam does not use OIDC sign-out.
5. **Trusted Origins → Base URIs:** leave blank. That field is for hosting Okta's Sign-In Widget
   yourself, which Nijam does not use.
6. Save, then copy the **Client ID** and the **Client secret**.

## 2. Find your issuer URL

Your issuer is your Okta **org domain**. To find it, click your **username in the top-right corner** of
the Okta Admin Console: the domain (for example `https://dev-123456.okta.com`) is listed in the
dropdown.

Confirm it by opening `https://dev-123456.okta.com/.well-known/openid-configuration`. It should return
JSON. A wrong issuer is the most common cause of a failed sign-in. Use the org domain, not the `-admin`
console URL.

## 3. Set the variables in Nijam

Add the three values to the API's environment:

```bash title=".env"
SSO_ISSUER_URL=https://dev-123456.okta.com
SSO_CLIENT_ID=<client-id>
SSO_CLIENT_SECRET=<client-secret>
SSO_PROVIDER_NAME=Okta
```

Run `docker compose up -d`. The sign-in page now shows **Continue with Okta**.

## 4. Assign users: the Federation Broker Mode gotcha

If you try to assign users and Okta says:

> It is not possible to assign users to an AppInstance that has Federation Broker Mode enabled

then **Federation Broker Mode (FBM)** is on. With FBM on, _every_ user in your Okta org can use the app
without being assigned, which means every one of them can sign in to Nijam. You cannot assign
individual users, and the app does not appear as a dashboard tile.

To choose who gets in, and to show the tile, turn FBM off:

1. **Applications → your app → General → General Settings → Edit.**
2. Find **Federation Broker Mode** and turn it **off**. Save.
3. Go to the **Assignments** tab and assign your users or groups.

:::note
- With FBM **off**, assignment is enforced. **Assign yourself** before you test, or Okta blocks you.
- Sign-in that starts from Nijam's sign-in page works either way. FBM only changes who is allowed in
  and whether there is a tile.
:::

## 5. Add Nijam to the Okta dashboard

To let people open Nijam from their Okta dashboard, point Okta's **Initiate login URI** at Nijam's
start link.

1. The start link is `{API_PUBLIC_URL}/v1/auth/sso/start`, for example
   `https://api.nijam.example.com/v1/auth/sso/start`.
2. In the Okta app: **General → LOGIN** section, set:
   - **Login initiated by:** App and Okta sign-on page.
   - **Initiate login URI:** the start link.
   - **Application visibility:** check **Display application icon to users**.
3. Optionally upload the Nijam logo for the tile.

:::caution
The **Initiate login URI must be HTTPS** and reachable from the person's browser.
:::

Assigned users now see a **Nijam** tile on their Okta dashboard. A click sends them through the start
link to Okta and back into Nijam, signed in.

## 6. Decide on enforcement and auto-join

Sign in once through Okta to confirm it works. Then, if you want them:

- [`SSO_ENFORCED=true`](/self-hosting/single-sign-on/#require-single-sign-on) makes Okta the only way
  to sign in. Read how to recover first: if Okta is unreachable, nobody can sign in until you unset it.
- [`SSO_AUTO_JOIN_ORG_ID`](/self-hosting/single-sign-on/#add-people-to-an-organization-automatically)
  adds each person who signs in to one organization, as a member.

Unassigning someone in Okta stops their next sign-in. It does not remove them from an organization or
end an open session: see [Removing someone](/self-hosting/single-sign-on/#removing-someone).

## Troubleshooting (Okta)

| What you see                                                          | Fix                                                                                                                                                          |
| --------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| "It is not possible to assign users… Federation Broker Mode enabled"  | Turn **Federation Broker Mode** off (step 4), then assign users.                                                                                             |
| The tile shows a `NOT_FOUND` JSON error                               | Single sign-on is off on the instance. The three `SSO_*` variables are not all set, or the API was not recreated with `docker compose up -d`.                |
| Sign-in fails before you reach Okta                                   | Wrong issuer URL. You likely used the `-admin` console URL. Use the org domain and confirm its `/.well-known/openid-configuration` loads.                    |
| A `redirect_uri` mismatch at Okta                                     | The **Sign-in redirect URI** in Okta must exactly match `{API_PUBLIC_URL}/v1/auth/sso/callback`. Check the value of `API_PUBLIC_URL`.                        |
| Okta rejects the Initiate login URI                                   | It must be **HTTPS** and a real, reachable host.                                                                                                             |
| Okta says the user is not assigned to the app                         | Assign them on the **Assignments** tab (step 4).                                                                                                             |
| Nobody can sign in and `SSO_ENFORCED` is on                           | Okta is unreachable or misconfigured. Unset `SSO_ENFORCED` and run `docker compose up -d` to restore password sign-in.                                       |
