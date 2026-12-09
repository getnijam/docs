---
title: Runs & tests
description: How a test run maps to Nijam, and what counts toward your usage.
sidebar:
  order: 3
---

## Runs

A **run** is one test-run invocation (e.g. `playwright test`, `pytest`, or `vitest run`). When the suite
finishes, the reporter ships the run to Nijam with everything needed to place it in history:

- **Results** - every test that executed, with its status (passed, failed, timed out, skipped) and
  duration.
- **Git & CI metadata** - commit, branch, PR number, CI run id, CI run URL, and the git author
  (email + name). On supported CI providers these are [detected automatically](/reporter/playwright/ci-integration/).
- **Environment** - the optional [`environment`](/reporter/playwright/environments/) tag, or **Unset** if you didn't
  pass one.

Runs are listed newest-first in the dashboard, and you can filter by branch, environment, and status.

## Tests

Within a run, each test is a **test result**. Across runs, results for the same test accumulate into that
test's **history** - the timeline that tells you whether a failure is new, recurring, or
[flaky](/concepts/flakiness/). The test detail page shows that history alongside the test's source and its
latest failure detail (and trace, on Playwright).

## Retries

Retries are reported as part of the run. A test that fails then passes on retry is recorded as such - which
is exactly the signal Nijam uses to flag flakiness. Each framework has its own retry mechanism: Playwright
`retries`, Vitest `retry`, and pytest via the [`pytest-rerunfailures`](https://pypi.org/project/pytest-rerunfailures/)
plugin.

## Expected failures

A test that is *meant* to fail is recorded the way its framework judges it, not by its raw result. On
Playwright, a test marked [`test.fail()`](https://playwright.dev/docs/test-annotations#fail) counts as
**passed** in Nijam when it fails, exactly as `playwright test` reports it, and its assertion error isn't
stored (there is nothing to triage). The inverse also holds: if such a test *passes*, Playwright calls that
a failure, and so does Nijam, with the error `Expected to fail, but passed.`

The same rule applies to pytest `xfail` (recorded as skipped, like pytest's own `x` outcome, and as failed
when a `strict=True` xfail passes) and to Vitest `test.fails`. There is nothing to configure: run statuses
in Nijam always match the ones your framework prints.

## What counts toward usage

Usage is counted in **test results**. One stored test result is one test, and Playwright, pytest and
Vitest all count the same. A run of 200 tests with no retries adds 200.

- **Retries count.** A test that fails twice and passes on the third attempt stores three results.
- **Shards count.** Every shard's results are added to the same organization's total.
- **The total is per organization, per monthly cycle.** The cycle starts on the day of the month the
  organization was created and resets at midnight UTC.

The count only matters on an instance with a limit:

- **An instance you run** has no limit unless its operator sets
  [`MAX_TESTS_PER_MONTH`](/self-hosting/configuration/#limits).
- **nijam.dev**, the hosted sandbox, allows **1,000 test results per organization per cycle**. Past that,
  results are not recorded until the cycle resets. Your CI is never failed.

See [Hosted sandbox limits](/self-hosting/hosted-sandbox/) for what happens at the limit, and
[How the monthly cycle counts](/self-hosting/configuration/#how-the-monthly-cycle-counts) for the exact
rules.

## Deleting a run

**Admins** can delete an individual run from its **⋮ menu** in the runs list (you confirm by typing
`delete`). This permanently removes the run, its test results, and its stored artifacts (traces,
screenshots, videos) - it can't be undone. Members can't delete runs (see [Roles and
permissions](/concepts/organizations/#roles-and-permissions)). To remove an entire project at once,
see [Deleting a project](/concepts/projects/#deleting-a-project).
