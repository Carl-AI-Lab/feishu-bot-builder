# Authentication and least privilege

Verified: 2026-12-31. Always re-check the permission requirement displayed on each endpoint before changing a production app.

## Outbound custom-app bot

Use application credentials through the official SDK:

```text
LARK_REGION=cn|global
LARK_APP_ID=cli_xxx
LARK_APP_SECRET=<secret>
LARK_CHAT_ID=oc_xxx
```

The SDK obtains and refreshes the `tenant_access_token`; application code must not persist or log that token.

Minimum scopes for sending an Excel attachment to a configured group:

| Operation | Scope | Required? |
|---|---|---|
| Send as the bot | `im:message:send_as_bot` | Yes |
| Upload message files/images | `im:resource` | Yes for an `.xlsx` attachment |
| List/read chats to discover or validate a chat ID | `im:chat:readonly` | Optional; omit when `LARK_CHAT_ID` is configured and no lookup is performed |

Do not request broad message, contact, chat-management, document, calendar, or Base scopes unless a concrete endpoint requires them.

## Conversational / P2P bot minimal scopes

When an approved requirement includes private (P2P) interactive chat, request only the scopes required by active features:

| Operation | Scope / Event | Required? |
|---|---|---|
| Receive private (P2P) messages | `im:message.p2p_msg:readonly` + event `im.message.receive_v1` | Yes for P2P chat |
| Send replies as the bot | `im:message:send_as_bot` | Yes |
| Upload outbound files/images | `im:resource` | Yes when sending files/images |
| Download files/images attached to user messages | `im:message:readonly` | Yes when reading inbound message resources with tenant token |
| Add/remove typing-indicator emoji reactions | `im:message.reactions:write_only` | Optional |

## User identity and external chat boundaries

- `open_id` (`ou_...`) is scoped to a single app; `union_id` (`on_...`) is stable across multiple apps **only when all apps belong to the same Feishu/Lark organization**. Never assume `union_id` matches across different tenants/organizations.
- Cross-tenant / external P2P access requires tenant/personal verification and explicit external-chat configuration in the developer console; test both internal and external accounts before opening broader access.

## Console/tenant steps

1. Create a custom app in the correct Feishu/Lark developer console.
2. Enable the bot capability.
3. Add only the scopes required by implemented endpoints.
4. Create and publish a version; obtain tenant-admin approval where required.
5. Install the app for the intended tenant/audience.
6. Add the bot to the target group and configure its `oc_...` chat ID.

Permission changes usually require a new release/approval before they take effect. Treat release and tenant installation as separate from local code completion.

## Outbound-only exclusions

An outbound-only sender does not receive callbacks, so it needs none of the following:

- event subscription;
- `Verification Token`;
- `Encrypt Key`;
- callback URL or public HTTP server;
- message-receive event scopes.

Add those only when inbound behavior is an approved requirement.

## Secret handling

- Commit `.env.example`, never `.env`.
- Prefer the deployment platform's secret manager in production.
- Redact app IDs except for a short fingerprint; never log secrets, tokens, Webhook URLs, signed authorization URLs, or complete private message payloads.
- Rotate any credential that appears in source, logs, screenshots, tickets, prompts, or chat.
- A `doctor` command may test authentication only after explicit live-access approval; its output must remain redacted.

## Primary sources

- [Official OpenAPI SDK authentication/client example](https://github.com/larksuite/oapi-sdk-python)
- [Send message endpoint](https://open.larksuite.com/document/server-docs/im-v1/message/create)
- [Upload file endpoint](https://open.larksuite.com/document/server-docs/im-v1/file/create)
- [Feishu send message endpoint](https://open.feishu.cn/document/server-docs/im-v1/message/create)
- [Feishu upload file endpoint](https://open.feishu.cn/document/server-docs/im-v1/file/create)
- [Feishu user identity overview](https://open.feishu.cn/document/platform-overveiw/basic-concepts/user-identity-introduction/introduction)
- [Feishu external chat bot guide](https://open.feishu.cn/document/develop-robots/add-bot-to-external-group)

