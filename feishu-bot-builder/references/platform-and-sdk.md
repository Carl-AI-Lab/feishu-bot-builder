# Platform and SDK selection

Verified: 2026-12-31.

## Current official Python packages

| Need | Package | Verified version | Use |
|---|---|---:|---|
| Direct server OpenAPI | `lark-oapi` | `lark-oapi==1.12.0` | Token management, typed OpenAPI requests, and `lark.ws.Client` long-connection transport |
| Conversational/event abstraction | `lark-channel-sdk` | `lark-channel-sdk==1.4.0` | Message/event transport, normalized messages, cards, policy and security controls |

The official OpenAPI SDK supports Python 3.8+. Use the repository's supported Python version and preserve an existing working pin (e.g. `1.7.3+`) unless upgrading intentionally.

`lark_oapi.channel` remains a compatibility path, but the official repository says new Channel features are added only to the standalone `lark-channel-sdk`. New conversational bots therefore use:

```python
from lark_channel import FeishuChannel
```

If the integration only makes direct API calls, use `lark_oapi.Client` instead of Channel.

## Region and domain

| Tenant | OpenAPI base domain | Direct client |
|---|---|---|
| Feishu China | `https://open.feishu.cn/` | SDK default, but configure/record the region explicitly |
| Global Lark | `https://open.larksuite.com/` | `lark.Client.builder().domain(lark.LARK_DOMAIN)` |

`FeishuChannel` also accepts a `domain` argument. Its default is the Feishu China domain, so a global Lark integration must pass the global domain explicitly.

Never mix a China app credential with the global domain or the reverse. A failed `doctor` check must show the selected region and a redacted app ID fingerprint, not the secret.

## Selection rules

- Custom Webhook (v2): simple one-group push; no general `.xlsx` file workflow. Validate the URL strictly against `https://open.feishu.cn/open-apis/bot/v2/hook/<id>` or `https://open.larksuite.com/open-apis/bot/v2/hook/<id>` (no query/fragment), compute HMAC-SHA256 over `f"{timestamp}\n{secret}"` when signing is enabled, and verify `code == 0` / `StatusCode == 0` in the response.
- Direct OpenAPI: scheduled/outbound app messages, images, and files; no inbound event service.
- Channel SDK: only when receiving or replying to events/messages, streaming, or handling cards.
- Multi-bot topology: run one lightweight WebSocket receiver subprocess per app writing deduplicated events into a durable local inbox (e.g. SQLite), decoupled from outbound workers/schedulers. Note that a single app supports cluster-mode WebSocket connections (messages are delivered to one connected client).
- Use the project's existing web framework for HTTP webhook transport. Do not add Flask as a universal default.

## Primary sources

- [Official Python OpenAPI SDK](https://github.com/larksuite/oapi-sdk-python)
- [Official OpenAPI SDK release on PyPI](https://pypi.org/project/lark-oapi/)
- [Official standalone Channel SDK](https://github.com/larksuite/channel-sdk-python)
- [Official Channel migration/reference notice](https://github.com/larksuite/oapi-sdk-python/blob/v2_main/doc/channel.md)
- [Official Channel quickstart](https://github.com/larksuite/oapi-sdk-python/blob/v2_main/doc/channel/quickstart.md)
- [Official Channel SDK release on PyPI](https://pypi.org/project/lark-channel-sdk/)
