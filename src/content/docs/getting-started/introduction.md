---
title: Introduction
description: What Nijam is, the problem it solves, and how the pieces fit together.
sidebar:
  order: 1
---

**Nijam is test analytics for Playwright, pytest, and Vitest.** It takes the runs your CI already produces
and turns them into history you can reason about - which tests are flaky, which ones regressed, and the
failure detail behind every red build. Think Sentry, but for your tests.

Nijam is **open source** under the MIT license. You can [run it on your own infrastructure](/self-hosting/deploy/),
or try it first on [nijam.dev](https://www.nijam.dev), the hosted sandbox.

## The problem

A single test report tells you about **one run**. It can't tell you that a test has failed 3 of the last 20
times, that it only breaks on one browser or environment, or that it started flaking after a specific
commit. That context lives across runs - and it's exactly what you need to decide whether a red build is a
real regression or just noise.

## How it works

Nijam has three pieces:

1. **The reporter** - one per framework: [`@nijam/pw-reporter`](/reporter/playwright/installation/) for Playwright
   (`playwright.config.ts`), [`pytest-nijam`](/reporter/pytest/installation/) for pytest, and
   [`@nijam/vitest-reporter`](/reporter/vitest/installation/) for Vitest. After each run it ships the results
   (plus the failing line, error log, and test source - and traces, on Playwright) to the Nijam API. It's
   **fail-soft**: if Nijam is unreachable, it logs a `[nijam]` warning and gets out of the way - it will
   never break your CI.
2. **The API** - receives runs, stores history, scores flakiness, and keeps your artifacts. The ingestion
   endpoints are identical across frameworks. The hosted sandbox's API is `https://api.nijam.dev`; an
   instance you run has its own URL.
3. **The dashboard** - where you browse runs, drill into a test's history, read failures (and watch
   Playwright traces), and manage your team. The hosted sandbox's dashboard is
   [nijam.dev](https://www.nijam.dev).

```
Playwright / pytest / Vitest CI  ──(reporter)──▶  Nijam API  ──▶  Dashboard
   test run            results + failing line          history,        run lists,
                       + error log + source            flakiness        test detail,
                       (+ traces on Playwright)        scoring          failures
```

## What you get

- **Run history** - every run stored with its commit, branch, PR, CI link, and git author.
- **Flakiness scoring** - tests that pass and fail on the same code are detected and ranked.
- **Failure detail** - the error log and the failing line for every framework; plus Playwright traces for
  failed/timed-out tests, streamed straight to storage.
- **Inline source** - the test that produced a result, rendered alongside its run history.
- **Environments** - tag each run (`staging`, `production`, …) and filter the dashboard by target.

## Open source: self-hosted or hosted

The API and the dashboard are open source, like the reporters. There are two ways to use Nijam, and
they run the same software:

- **Your own instance.** Deploy the API and the dashboard with Docker Compose, on your own Postgres and
  storage bucket. Every feature is included, [single sign-on](/self-hosting/single-sign-on/) too, and
  there are no limits unless you set them. Start with [Deploy](/self-hosting/deploy/).
- **The hosted sandbox.** [nijam.dev](https://www.nijam.dev) is a free instance for a first look. It
  records up to **1,000 test results per organization per monthly cycle**, allows **one organization per
  account**, and has every feature except single sign-on. See
  [Hosted sandbox limits](/self-hosting/hosted-sandbox/).

History does not move between the two: an instance you deploy starts empty.

## Next step

Head to the [Quickstart](/getting-started/quickstart/) to go from sign-up to your first run.
