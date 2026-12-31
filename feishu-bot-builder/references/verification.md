# Verification and release gates

## Local checks

- Import the exact pinned SDKs under the production Python version.
- Run format, lint, type checks, unit tests, and secret scanning.
- Test Feishu China and global Lark domain selection without network calls.
- Test every supported request builder against a fake SDK client.
- Test redaction: secrets, tokens, complete Webhook URLs, and private payloads must not appear in logs or exceptions.
- Test deterministic `uuid`, duplicate invocation, partial-send recovery, timeout, retry cap, `Retry-After`, malformed payload, missing scope, invalid chat ID, and stale artifacts.
- Freeze the timezone and test daylight-saving boundaries when the business schedule is not UTC.

## Operator commands

An outbound production adapter should normally expose:

- `doctor`: validate configuration, dependency versions, region, destination shape, filesystem access, and redaction; network probes require explicit authorization.
- `validate-artifacts`: verify schema, hashes, freshness, completeness, and expected file names without sending.
- `send-once --dry-run`: build and record the intended requests without contacting Feishu/Lark (keep `LARK_DRY_RUN=true` as the default until live sends are explicitly authorized).
- `send-once`: perform one idempotent delivery (for live canary sends, support `--expected-chat-name` matching the configured `chat_id` so a misconfigured ID fails closed before sending).
- `run-scheduler`: run the scheduler with a singleton/leader lock and persisted job state.

## Live canary gate

Do not send a live canary unless the user explicitly authorizes the exact tenant/group and content. When authorized:

1. use a dedicated test group when possible;
2. send one non-sensitive summary and one small test file;
3. verify the returned message IDs and visible attachment;
4. retry the same logical delivery and prove it does not duplicate;
5. preserve request/log IDs and a redacted receipt.

Local tests do not prove tenant permissions, group membership, live file limits, corporate egress, or scheduler availability. Report those as unverified until the canary or deployment environment proves them.

## Completion language

- `local verified`: offline checks passed; no live platform claim.
- `tenant canary verified`: one approved group received the expected artifacts.
- `production verified`: scheduler, secrets, locking, monitoring, and repeated deliveries were observed in the production environment.

Never collapse these three states into “done.”

## Primary sources

- [Official Python OpenAPI SDK](https://github.com/larksuite/oapi-sdk-python)
- [Official Python SDK examples](https://github.com/larksuite/oapi-sdk-python-demo)
- [Official Channel security guide](https://github.com/larksuite/channel-sdk-python/blob/main/docs/security.md)
- [Global Lark developer documentation](https://open.larksuite.com/document/)
- [Feishu developer documentation](https://open.feishu.cn/document/)
