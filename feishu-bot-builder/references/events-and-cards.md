# Inbound events, conversations, and cards

Read this file only when the approved requirement includes inbound messages/events, replies, streaming output, or card actions.

## Current Channel SDK

For new work, install the standalone `lark-channel-sdk` and import:

```python
from lark_channel import FeishuChannel, SecurityConfig
```

`lark_oapi.channel` is a legacy compatibility surface. New Channel features are delivered to the standalone package.

## Transport choice

- `WebSocket`: local development, a single long-running worker, or a topology without a public callback gateway.
- `HTTP webhook`: multiple instances, an existing public gateway, centralized ingress controls, or platform-managed horizontal scaling.

Use the repository's existing HTTP framework. The official Channel object handles the webhook request; Flask is not mandatory.

Inbound transports require the corresponding console event subscriptions and event-specific scopes. Webhook transport also requires correct verification/signature/decryption configuration. Do not copy a raw callback handler that trusts JSON without verification.

## Security migration

The official Channel SDK defaults to `compat` for migration compatibility. For an existing production integration:

1. deploy `SecurityConfig(mode="audit")` with an audit recorder;
2. resolve every compatibility warning;
3. move to `SecurityConfig(mode="strict")`;
4. verify signatures, encrypted events, WebSocket limits, token storage, generic error responses, and safe text rendering.

New production implementations should target strict behavior from the start. Never use the development-only plaintext file token store in production.

## Event correctness and session isolation

- Persist inbound events into a durable local inbox (e.g. SQLite keyed by `event_id` / `message_id`) before business work so restarts never replay or drop messages.
- Acknowledge callbacks inside the platform deadline; put slow work on an idempotent queue.
- Enforce group/user allowlists (`union_id` for same-org multi-app bots, `open_id` per app), explicit opt-in onboarding instead of open access, mention policy, payload/attachment count & size limits, and concurrency limits.
- Isolate conversation state, temp files, and working directories per `(app_id, user_id, chat_id)`.
- Respect message text length caps (split long replies cleanly or deliver full exports as `.xlsx`/`.pdf`/`.csv` attachments).
- Treat sender IDs and card action values as untrusted input.
- Never echo signed authorization links, meeting passwords, secrets, or raw exception details into a chat.

## Cards (JSON 2.0 & streaming)

- Prefer **Card JSON 2.0** (`"schema": "2.0"`) for rich Markdown, structured layouts, and AI streaming card updates; generate and verify cards with the official card builder rather than preserving a stale JSON 1.0 catalog as an API contract.
- Validate actions server-side; never authorize an operation solely from a client-supplied card value.
- Store a stable action ID and idempotency key; deduplicate repeated callbacks.
- Keep callback and card-update tests offline with signed fixtures/fake clients.

## Primary sources

- [Official standalone Channel SDK](https://github.com/larksuite/channel-sdk-python)
- [Official Channel reference and compatibility notice](https://github.com/larksuite/oapi-sdk-python/blob/v2_main/doc/channel/reference.md)
- [Official Channel quickstart](https://github.com/larksuite/oapi-sdk-python/blob/v2_main/doc/channel/quickstart.md)
- [Official Channel security guide](https://github.com/larksuite/channel-sdk-python/blob/main/docs/security.md)
- [Feishu card builder](https://open.feishu.cn/tool/cardbuilder)
- [Global Lark send message endpoint](https://open.larksuite.com/document/server-docs/im-v1/message/create)

