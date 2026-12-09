---
title: Organizations
description: How organizations, roles and permissions, members, invitations, and usage work in Nijam.
sidebar:
  order: 1
---

An **organization** is the top-level container in Nijam. It holds your [projects](/concepts/projects/),
your runs, and your team. When you sign in, you land on a picker of the organizations you belong to.

## Roles and permissions

Every member of an organization has one of two roles:

- **Admin**: full control. Admins manage people (invite, remove, change roles), edit organization
  settings, delete runs, and delete the organization.
- **Member**: full access to the day-to-day work. Members view everyone and everything, and create and
  edit projects, runs, and secret keys. They **can't** manage people or organization settings.

The person who **creates** an organization becomes its first admin. Admins promote or demote members from
the **Users** screen (pick a role from the dropdown next to each member).

### Who can do what

| Action                                   | Admin | Member |
| ---------------------------------------- | :---: | :----: |
| View members, projects, runs, and usage  |   ✓   |   ✓    |
| Create & edit projects                   |   ✓   |   ✓    |
| Create & revoke secret keys              |   ✓   |   ✓    |
| Delete a project                         |   ✓   |   -    |
| Delete a run                             |   ✓   |   -    |
| Invite / remove members, change roles    |   ✓   |   -    |
| Edit organization settings (name, logo)  |   ✓   |   -    |
| Delete the organization                  |   ✓   |   -    |

Members can still open the **Users** screen, read-only. The **Usage** screen is the same for everyone in
the organization: the test results reported in the current cycle, and the limits set on the instance.

:::note
An organization must always have at least one admin - you can't remove or demote the last one.
:::

## Members

There is no member limit. An organization can have any number of members, on the hosted sandbox and on
an instance you run yourself.

## Invitations

**Admins** invite teammates by **email** from the organization's **Users** screen, choosing whether the
invitee joins as a **member** (the default) or an **admin**. They receive an invite link; when they accept
(signing in or creating an account with the invited email) they join the org with that role. An invitation
is tied to the email it was sent to - accepting it from a different account shows a "wrong account"
prompt so you can switch.

On an instance with [sign-up turned off](/self-hosting/configuration/#turning-sign-up-off), an invitation
is the only way to get an account without single sign-on. Invitations are sent by email, so a
self-hosted instance needs a [mailer](/self-hosting/configuration/#email) for them. Without one, the
invite link is only printed in the API log.

## Joining through single sign-on

On a self-hosted instance with [single sign-on](/self-hosting/single-sign-on/), the operator can name
one organization that everyone who signs in through the identity provider is added to, as a member. See
[Add people to an organization automatically](/self-hosting/single-sign-on/#add-people-to-an-organization-automatically).

Without that setting, signing in through the provider gives a person an account but no organization.
They still need an invitation.

## Creating organizations

How many organizations an account can create depends on the instance:

- **On nijam.dev**, the hosted sandbox, an account can create **1 organization**.
- **On an instance you run**, there is no limit unless the operator sets
  [`MAX_ORGS_PER_USER`](/self-hosting/configuration/#limits).

The limit counts organizations you *create*, not organizations you *belong* to. Joining by invitation is
never limited, so you can be a member of any number.

## Deleting an organization

An **admin** can delete an organization from **Settings → Danger zone** (you confirm by typing the
organization's name). Deletion permanently removes the org and everything attached to it - members,
pending invitations, and the logo.

You must **delete all of its projects first** - an organization with projects can't be deleted. This is a
guard against wiping a lot of run history behind a single click.

## Usage

Usage is counted **per organization**. Each organization has its own monthly cycle, which starts on the
day of the month the organization was created, and its own count of test results. One organization
reaching a limit does not affect another.

An instance only has a limit if its operator set one. See
[What counts toward usage](/concepts/runs-and-tests/#what-counts-toward-usage) and
[Hosted sandbox limits](/self-hosting/hosted-sandbox/).
