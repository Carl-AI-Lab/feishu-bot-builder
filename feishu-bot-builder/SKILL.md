---
name: feishu-bot-builder
description: Use when the user asks to build, update, review, or troubleshoot a Feishu/Lark bot, custom Webhook, scheduled group notification, file delivery, event subscription, interactive card, or official SDK integration.
---

# Feishu/Lark Bot Builder

Build the smallest Feishu/Lark integration that satisfies the business contract. This Skill was checked against official SDKs and documentation on 2026-12-31; re-check the linked primary sources before adding or upgrading production dependencies.

## Hard boundaries

- Never print, commit, paste into examples, or send `App Secret`, Webhook secrets, access tokens, `Verification Token`, or `Encrypt Key`.
- Treat dependency installation, app permission changes, app release, deployment, and live messages as external mutations. Obtain the user's explicit authority for each action not already authorized.
- Do not add event handling, a web framework, a public callback, or the Channel SDK to an outbound-only sender.
- Do not use a custom Webhook when the requirement includes uploading and sending a general file such as `.xlsx` or message images via OpenAPI.
- Keep data collection, business calculations, report generation, and AI reasoning outside the delivery adapter unless the user explicitly scopes them into the same project.
- Keep operational failure alerts on a separate alert Webhook/chat (`LARK_ALERT_WEBHOOK` / `LARK_ALERT_CHAT_ID`) that fails closed to local logs; never disguise an alert as a normal business report.

## Route first

| Requirement | Integration shape | Default implementation |
|---|---|---|
| One group, simple one-way text/post/card/image, no app permissions or general file upload | 自定义 Webhook | HTTPS POST to the group Webhook; enable keyword/IP/signature controls as appropriate |
| Scheduled or event-triggered outbound messages/files using app identity | 出站 OpenAPI | Custom app bot + `lark_oapi.Client` |
| Receive messages/events, commands, replies, streaming responses, or card actions | 会话型机器人 | `lark-channel-sdk`; `from lark_channel import FeishuChannel` |

For outbound OpenAPI, do not create an inbound stack: 不需要事件订阅、不需要 Verification Token、不需要 Encrypt Key、不需要 Flask。

Read [platform-and-sdk.md](references/platform-and-sdk.md) before selecting packages or domains.

## Workflow

1. Inspect the existing repository, runtime, deployment topology, and uncommitted changes.
2. Freeze one sentence containing trigger, payload, destination, schedule, and failure policy. Ask only for a missing choice that materially changes the design.
3. Choose Feishu China or global Lark explicitly; never infer the domain from the package name.
4. Derive least-privilege scopes from the exact endpoints. Read [auth-and-permissions.md](references/auth-and-permissions.md).
5. Write tests against a fake SDK transport before implementation. No test may contact a live tenant.
6. Implement one vertical slice: validate input → build request → classify response → persist delivery state → expose an operator command.
7. For attachments, follow [outbound-files.md](references/outbound-files.md). For inbound events or cards, follow [events-and-cards.md](references/events-and-cards.md).
8. Run the checks in [verification.md](references/verification.md), inspect the diff, and report verified facts, unknowns, and actions not performed.

## Required implementation properties

- Configuration comes from environment variables or an existing secret manager. `.env.example` contains names and placeholders only.
- SDK clients set an explicit region/domain, request timeout, conservative retry policy, and non-secret structured logging.
- Retries are bounded. Retry transient transport/server/rate-limit failures with jitter; do not retry invalid payloads or missing permissions as if they were transient.
- Outbound sends use deterministic `uuid` values plus persistent local delivery state. A retry must resume a partial delivery without duplicating completed messages.
- Log the platform request/log ID, operation, destination fingerprint, idempotency key, and result code; never log payloads that may contain secrets or private data by default.
- Provide `doctor`/configuration validation and a default-safe `--dry-run` path (`LARK_DRY_RUN=true` until live send is explicitly authorized) before any live canary.

## Output contract

When handing off a bot implementation, state:

- chosen integration shape and why;
- exact SDK versions, region/domain, scopes, and environment variable names;
- files changed and commands to validate them;
- whether a live canary, app release, deployment, commit, or push occurred;
- remaining tenant-admin steps and unverified platform limits.
