---
title: Hosted sandbox limits
description: What nijam.dev allows, what happens when an organization reaches 1,000 test results in a monthly cycle, and what to do when you need more.
sidebar:
  order: 8
---

[nijam.dev](https://www.nijam.dev) is the hosted sandbox: a free instance of Nijam for trying it on your
own suite. It runs the same software you can [deploy yourself](/self-hosting/deploy/), with two limits
set.

## What nijam.dev allows

|                 | nijam.dev                                                | Your own instance           |
| --------------- | -------------------------------------------------------- | --------------------------- |
| Test results    | **1,000** per organization per monthly cycle             | No limit unless you set one |
| Organizations   | **1** per account. Joining by invitation is not limited. | No limit unless you set one |
| Members         | No limit                                                 | No limit                    |
| Single sign-on  | Not available                                            | Available                   |
| Everything else | The same                                                 | The same                    |

The sandbox is free. There is nothing to buy and no way to raise its limits.

1,000 test results is a few runs of a small suite. A suite that runs on every push reaches the limit
within days. That is intended: the sandbox is for a first look, and daily CI belongs on your own
instance.

## How test results are counted

- **One test result is one reported attempt.** Retries and shards count. Playwright, pytest and Vitest
  count the same.
- **The count is per organization.** Each organization has its own 1,000.
- **The cycle follows the organization.** It starts on the day of the month the organization was
  created and resets at midnight UTC. An organization created on the 15th resets on the 15th of every
  month.
- **The batch that crosses the limit is stored in full**, so the count can end above 1,000, for
  example 1,012 of 1,000.

The organization's **Usage** screen shows the count for the current cycle and the reset date.
[How the monthly cycle counts](/self-hosting/configuration/#how-the-monthly-cycle-counts) has the full
rules.

## What happens at the limit

- **Results past the limit are not recorded.** The API refuses them with `402 USAGE_LIMIT_REACHED`. They
  are not stored later either.
- **Your CI is never failed.** The reporter does not change the exit code of your test run. Tests run,
  pass and fail exactly as before.
- **Reporting resumes at the reset date.** The first run after the cycle resets is recorded again. There
  is nothing to do.
- **What is already recorded stays.** Runs from before the limit remain in the dashboard.

The reporter logs this once per run, then stops sending for the rest of that run:

```text
[nijam] Monthly test limit reached for this organization (1000 of 1000).
[nijam] Results past the limit were not recorded. Reporting resumes Dec 15, 2026.
[nijam] Your test run is unaffected. No limit on your own instance: https://nijam.dev/self-host
```

The date in the second line is your organization's reset date. In the dashboard, a banner and the
**Usage** screen say the same thing.

Older versions of the reporters log one different line at the limit. The behaviour is the same. Update
the reporter package to get the lines above.

A self-hosted instance whose operator set `MAX_TESTS_PER_MONTH` behaves the same way, and its reporters
print the first two lines only.

## One organization per account

On nijam.dev an account can create one organization. Once you have created it, **New organization** is
disabled.

The limit counts organizations you create, not organizations you belong to. Accepting an invitation is
never limited, so you can be a member of any number.

Organizations created before this limit existed stay and keep working, each with its own 1,000 test
results per cycle.

## No single sign-on

[Single sign-on](/self-hosting/single-sign-on/) is set by the operator of an instance, in its
environment. nijam.dev leaves it unset. Sign in with your email and a password, with Google, or with
GitHub.

## When you need more

Run your own instance. Nijam is open source under the MIT license, and an instance you run has no test
limit and no organization limit unless you set one. [Deploy](/self-hosting/deploy/) takes four commands.

History does not move with you. Nothing exports runs from nijam.dev and nothing imports them, so your
instance starts empty, with new project IDs and new API keys. See
[Moving from nijam.dev](/self-hosting/deploy/#moving-from-nijamdev).
