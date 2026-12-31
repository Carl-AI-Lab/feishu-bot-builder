# Outbound messages and file attachments

Use this path when a custom app bot sends scheduled or event-triggered messages without receiving Feishu/Lark events.

## Required flow

1. Validate the destination, business date, artifact hash, file extension, size, and freshness locally.
2. Build an explicit-domain `lark_oapi.Client` with a finite timeout.
3. Upload the file through `POST /open-apis/im/v1/files` using `file_type="xlsx"`, its real file name, and a binary file handle.
4. Read the returned `file_key`.
5. Send the summary through `POST /open-apis/im/v1/messages?receive_id_type=chat_id`.
6. Send the attachment with `receive_id_type=chat_id`, `msg_type="file"`, and JSON content containing the `file_key`.
7. Persist each platform message ID, request/log ID, response code, and completed state.

The typed request shape verified in `lark-oapi` (`1.7.3`–`1.12.0`) is:

```python
upload = CreateFileRequest.builder().request_body(
    CreateFileRequestBody.builder()
    .file_type("xlsx")
    .file_name(path.name)
    .file(file_handle)
    .build()
).build()

message = CreateMessageRequest.builder().receive_id_type("chat_id").request_body(
    CreateMessageRequestBody.builder()
    .receive_id(chat_id)
    .msg_type("file")
    .content(json.dumps({"file_key": file_key}))
    .uuid(message_uuid)
    .build()
).build()
```

Use `client.im.v1.file.create(upload)` and `client.im.v1.message.create(message)`. The official composite example passes the upload response data into the file message.

## Image attachments (`im/v1/images`)

When embedding PNG/JPEG charts or report snapshots in rich posts or cards:

1. Validate magic bytes (e.g. PNG header) and an explicit local byte-size cap before reading into memory.
2. Upload via `POST /open-apis/im/v1/images` (`image_type="message"`) and verify the returned key begins with `img_`.
3. Keep image-upload credentials isolated from untrusted report generators (pass bytes over a local pipe/socket or dedicated worker when report rendering is sandboxed).

## Idempotency, multi-chat broadcast, and partial recovery

- Derive a deterministic `uuid` separately for each logical message, keyed by `(destination chat_id, business date, schedule slot, report version, message kind)`. Never reuse a single delivery state or `uuid` across a multi-group broadcast loop.
- Persist a local state machine such as `PREPARED → UPLOADED → SUMMARY_SENT → FILE_SENT → COMPLETE`.
- On retry, resume from the last confirmed state. Do not resend a confirmed summary merely because the file send failed.
- Treat local state as the durable audit record; do not rely only on the remote `uuid` behavior.
- Route delivery-failure alerts through an independent `LARK_ALERT_WEBHOOK` (or dedicated `LARK_ALERT_CHAT_ID`) so main-app auth/permission failures still surface; if the alert channel itself fails, record locally and exit non-zero without recursing.

## Failure handling

- Transport errors, 5xx responses, and documented rate limits: bounded exponential backoff with jitter; honor `Retry-After` when present.
- `99991668`: token/authentication failure; let the official client refresh when supported, then make at most one controlled retry before alerting.
- `99991672`: permission denied; do not loop. Report the missing/invalid app permission and stop the send.
- `230001`: invalid message content; classify as a non-retryable payload/schema error.
- Missing group membership, invalid chat ID, stale artifact, hash mismatch, or partial input universe: fail closed and do not send the normal report.

Do not hardcode a file-size limit copied from an old article. Check the current upload endpoint before production rollout and expose the configured local maximum in `doctor` output.

## Primary sources

- [Official Python composite file-send example](https://github.com/larksuite/oapi-sdk-python-demo/blob/main/composite_api/im/send_file.py)
- [Global Lark upload file endpoint](https://open.larksuite.com/document/server-docs/im-v1/file/create)
- [Global Lark send message endpoint](https://open.larksuite.com/document/server-docs/im-v1/message/create)
- [Feishu upload file endpoint](https://open.feishu.cn/document/server-docs/im-v1/file/create)
- [Feishu send message endpoint](https://open.feishu.cn/document/server-docs/im-v1/message/create)

