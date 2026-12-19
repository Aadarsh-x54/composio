---
'@composio/python-sdk': patch
---

`triggers.parse()` now raises `WebhookPayloadError` when the request body is not valid UTF-8, as `sessions.webhooks.parse()` already does. It used to let a bare `UnicodeDecodeError` escape before the signature was checked. With `verify_secret`, the signature is still checked first over the raw bytes, so a forged body reports `WebhookSignatureVerificationError`.
