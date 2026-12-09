---
title: Single sign-on
description: Turn on OIDC sign-in for a self-hosted Nijam instance with environment variables. Works with Okta, Microsoft Entra ID, Keycloak or any OIDC provider that only your own people can sign in to.
sidebar:
  order: 3
---

:::caution[Nijam trusts the issuer completely]
Nijam lets in everyone the issuer signs in, under the email the issuer reports. There is no list of
allowed email domains and no second check. If that email belongs to an existing Nijam account, the
person is signed in to that account.

**Use an issuer that only your own people can sign in to**: your company's Okta org, your Microsoft
Entra ID tenant, a private Keycloak realm.

Do not use an issuer that anyone can get an account on:

- Google's shared issuer, `https://accounts.google.com`. For Google sign-in, use the
  [Google button](/self-hosting/configuration/#optional-integrations) instead.
- An Auth0 tenant with open sign-up.
- A Keycloak realm with open registration.

On an issuer like these a stranger can sign in and gets an account. They are added to the auto-join
organization if you set one. If the provider lets them claim someone else's email, they are signed in
as that person.
:::

Single sign-on lets your team sign in to Nijam with your company identity provider. It works with any
**OpenID Connect (OIDC)** provider and is set once for the whole instance, in the API's environment.
There is no settings page for it.

It exists only on instances you run. nijam.dev leaves these variables unset, so the hosted sandbox has
no single sign-on.

## How it works

- Nijam uses the OIDC **Authorization Code flow with PKCE**. It discovers your provider's endpoints
  from the issuer URL (`/.well-known/openid-configuration`), so nothing is provider-specific: Okta and
  Entra ID are set up the same way.
- The sign-in page shows a **Continue with SSO** button above the email and password form.
- A person's first sign-in creates their Nijam account. If an account with the same email already
  exists, the provider identity is linked to it and they keep that account.
- Single sign-on is **authentication only**. It gives a person an account, not a place in an
  organization. Membership comes from an [invitation](/concepts/organizations/#invitations) or from
  [`SSO_AUTO_JOIN_ORG_ID`](#add-people-to-an-organization-automatically).

## Before you start

- You can edit the API's environment and restart it. See [Configuration](/self-hosting/configuration/).
- You can create an OIDC application at your identity provider.
- `API_PUBLIC_URL` is the API's public origin. The redirect URI is built from it.
- [`SECRET_ENCRYPTION_KEY`](/self-hosting/configuration/#encryption-key) is set. The state of a sign-in
  is encrypted with it.

## 1. Create an OIDC app at your provider

:::tip
Using **Okta**? Follow [Single sign-on with Okta](/self-hosting/single-sign-on-okta/) instead. It covers
the exact screens and the Okta-specific gotchas.
:::

Create a **web application**: a confidential, server-side client that gets a **client secret**, not a
single-page or native app. Configure it with:

- **Sign-in redirect URI**: `{API_PUBLIC_URL}/v1/auth/sso/callback`. With the API at
  `https://api.nijam.example.com` that is:

  ```
  https://api.nijam.example.com/v1/auth/sso/callback
  ```

- **Grant type**: Authorization Code.
- **Scopes**: `openid`, `email`, `profile`.
- **Assignments**: assign the people or groups who should be able to sign in. Everyone you assign gets
  in.

Then copy the **issuer URL**, the **client ID** and the **client secret**.

:::note
The issuer URL is your provider's base URL for your tenant. Confirm it by opening its
`/.well-known/openid-configuration` in a browser: it should return JSON.
:::

## 2. Set the variables

| Variable                               | Required | What it does                                                                                                   |
| -------------------------------------- | -------- | -------------------------------------------------------------------------------------------------------------- |
| `SSO_ISSUER_URL`                       | Yes      | Your provider's OIDC issuer. Endpoints come from discovery.                                                    |
| `SSO_CLIENT_ID`<br>`SSO_CLIENT_SECRET` | Yes      | The credentials of the app you created at the provider.                                                        |
| `SSO_ENFORCED`                         | No       | `true` turns off password sign-in and Google and GitHub sign-in. See [Require single sign-on](#require-single-sign-on). |
| `SSO_AUTO_JOIN_ORG_ID`                 | No       | The ID of the one organization that people signing in are added to, as members, once per person. See [below](#add-people-to-an-organization-automatically). |
| `SSO_PROVIDER_NAME`                    | No       | The button label, for example `Okta` for "Continue with Okta". The default is "Continue with SSO".             |

```bash title=".env"
SSO_ISSUER_URL=https://dev-123456.okta.com
SSO_CLIENT_ID=<client-id>
SSO_CLIENT_SECRET=<client-secret>
SSO_PROVIDER_NAME=Okta
```

Run `docker compose up -d` to restart the API with the new values.

Single sign-on is on when the first three are all set. Setting only some of them, or setting
`SSO_ENFORCED` without them, stops the API at boot.

## 3. Sign in

Open your dashboard's sign-in page and choose **Continue with SSO** (or the name you gave the button).
You are sent to your provider and come back signed in.

Start with `SSO_ENFORCED` and `SSO_AUTO_JOIN_ORG_ID` unset, and test with one person before you set
either.

## Require single sign-on

`SSO_ENFORCED=true` turns off password sign-in and Google and GitHub sign-in for the whole instance. The
sign-in page then shows only the single sign-on button, with no password form and no sign-up link.

:::caution[If the provider is down, nobody can sign in]
With `SSO_ENFORCED=true` and the provider down or misconfigured, nobody can sign in, admins included.
Nothing in the dashboard can undo it. Test single sign-on end to end before you enforce it.
:::

To recover:

1. Unset `SSO_ENFORCED` in the API's environment.
2. Run `docker compose up -d`.

Password sign-in and Google and GitHub sign-in work again. Only the operator can do this, because it
needs access to the environment.

Accounts that were created through single sign-on have no password. After you lift enforcement, those
people set one with **Forgot password** on the sign-in page. Without a
[mailer](/self-hosting/configuration/#email) the reset link is only in the API log.

## Add people to an organization automatically

Without `SSO_AUTO_JOIN_ORG_ID`, a person who signs in through the provider gets an account and an empty
organization list. They need an invitation.

With it, each person who signs in through the provider is added to one organization, as a member.

### First-run order

The ID exists only once the organization does, so the first run goes in this order:

1. Sign in to the instance.
2. Create the organization.
3. Copy its ID from **Org settings → General**, in the **Organization ID** row.
4. Set `SSO_AUTO_JOIN_ORG_ID` to that ID.
5. Restart the API with `docker compose up -d`.

### The rules

- **Once per person.** Each person is added the next time they sign in through the provider. That
  includes people who signed in before you set the variable. Nijam records that it happened and does
  not repeat it.
- **Removed means removed.** A member an admin removes from the organization is not added back on their
  next sign-in.
- **Always as a member.** Promote admins by hand under **Org settings → Users**. The first admin is
  whoever created the organization.
- **Only through the provider.** Signing in with a password, Google or GitHub never adds anyone.
- **One organization.** Point the variable at a different organization and everyone is added to the new
  one, once, at their next sign-in. Nothing removes them from the old one.
- **A wrong ID never blocks sign-in.** If no organization has that ID, for example because it was
  deleted, the API logs an error at boot and starts anyway. People sign in without being added.
- **Not counted against `MAX_ORGS_PER_USER`.** That limit counts organizations a person created.

The **Users** screen of that organization shows a note that people who sign in through the provider
join it.

:::caution
Auto-join puts everyone in one organization. Anyone the provider lets in can see every project in it.
If you need separation, leave the variable unset and invite people, or limit who is assigned the app at
the provider.
:::

## Removing someone

Leaving the provider does not end someone's access by itself. There are two places to remove a person,
and each does one thing.

**Removing them at the provider** (unassigning the app, or deactivating the user) stops new sign-ins
through single sign-on. It does not:

- end a session that is already open,
- remove them from any organization,
- remove a password they set. They can still sign in with it, unless `SSO_ENFORCED` is on.

**Removing them under Org settings → Users** takes away their access to that organization's projects
and runs, and auto-join does not add them back. It does not:

- delete their Nijam account,
- stop them signing in. If they belong to no other organization, they land on an empty organization
  list.

To take away someone's access, do both: remove them at the provider, and have an organization admin
remove them under **Org settings → Users**.

**There is no SCIM.** Nijam does not sync users or groups from your provider, and nothing is
deprovisioned automatically.

## With sign-up turned off

[`SIGNUP_DISABLED=true`](/self-hosting/configuration/#turning-sign-up-off) does not close single sign-on.
Anyone the provider lets in still gets an account on their first sign-in. That is intended: it is the
same trust as the rule at the top of this page.

## Add Nijam to your provider's dashboard

People can also start from their provider's app list instead of the Nijam sign-in page. The link to put
on the app tile is:

```
{API_PUBLIC_URL}/v1/auth/sso/start
```

A click sends the person to your provider, where they usually have a session already, and back into
Nijam, signed in.

| Provider               | Where to add the link                                                                                                        |
| ---------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| **Okta**               | Your app → **General → Initiate login URI**. See [Single sign-on with Okta](/self-hosting/single-sign-on-okta/#5-add-nijam-to-the-okta-dashboard). |
| **Microsoft Entra ID** | The enterprise app → **Home page URL**. Assign users or groups and make the app visible. It then appears in **My Apps**.     |
| **Anything else**      | Use it as a bookmark or an internal "Sign in to Nijam" link.                                                                 |

The link holds no secret. The person still has to authenticate with your provider.

## Turning it off

Unset every `SSO_*` variable and run `docker compose up -d`. The button disappears from the sign-in
page.

Accounts and memberships stay. People who only ever signed in through the provider have no password:
they set one with **Forgot password**.

## Troubleshooting

| What you see                                              | Likely cause                                                                                                                                                              |
| --------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| The API does not start after you set the variables        | Only some of the three required variables are set, or `SSO_ENFORCED` is set without them. The API log has the reason.                                                        |
| No single sign-on button on the sign-in page              | The three required variables are not all set, or the API still runs with the old environment. Use `docker compose up -d`, not `docker compose restart`.                   |
| A redirect or `redirect_uri` error at your provider       | The redirect URI registered at the provider does not exactly match `{API_PUBLIC_URL}/v1/auth/sso/callback`. Check the value of `API_PUBLIC_URL`.                          |
| Sign-in fails before you reach the provider               | The issuer URL is wrong, or the API cannot reach it. Its `/.well-known/openid-configuration` must return JSON, from the machine the API runs on.                          |
| Someone signs in and sees no organization                 | They have no invitation and `SSO_AUTO_JOIN_ORG_ID` is unset, or it names an organization that does not exist, or an admin removed them from it earlier.                    |
| Nobody can sign in and `SSO_ENFORCED` is on               | The provider is down or misconfigured. Unset `SSO_ENFORCED` and run `docker compose up -d`. See [Require single sign-on](#require-single-sign-on).                        |
