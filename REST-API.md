# REST API

All current routes live under:

```text
adaptive-customer-engagement/v1
```

## Public routes

### `POST /track`

This is the main public tracking endpoint.

It accepts event payloads including:

- session UUID
- visitor UUID
- event UUID
- event type
- page URL and path
- post and taxonomy context
- product or brand context
- number ID where relevant
- UTM values
- limited metadata

The endpoint respects:

- the plugin enabled setting
- Do Not Track behaviour
- admin-user ignore rules
- rate limiting
- bot detection

### `GET /number/resolve`

This returns the most appropriate phone number for the current request context.

Useful request inputs include:

- `path`
- `utm_source`
- `utm_campaign`

The response can include:

- `number_id`
- `display_number`
- `e164_number`
- `label`

### Frontend assistant routes

- `POST /ai/chat/respond`
- `GET /ai/chat/conversation`
- `POST /ai/chat/typing`
- `POST /ai/chat/end`
- `GET /ai/chat/availability`
- `POST /ai/chat/contact`

These power the WordPress-managed website assistant, including message responses, persistent conversation recovery, typing state, live handover availability, and offline follow-up capture.

When frontend chat is admin-only, these assistant routes require an authorised admin session. An opted-in guest trial on the main homepage instead sends the signed `X-ACE-Chat-Beta` header supplied by `/?beta`; the header expires after an hour and is tied to that site's origin. Visiting another page or calling the REST route without the grant does not open the assistant. The separately configured public agent/MCP surface is suppressed for guests while the beta trial is enabled.

### Bot runtime routes

These routes are intended for bot middleware such as Lambda or another controlled runtime, not for open public use.

- `POST /bot/site-context/answer`
- `POST /bot/site-context/search`
- `GET /bot/site-context/document/{postId}`

They read from current published WordPress content so a bot can answer from live pages, posts, and WooCommerce products rather than relying only on pre-generated FAQ-style content.

The caller must send the saved webhook secret in the `X-ACE-Webhook-Secret` header.

## Admin routes

These routes require the plugin management capability and drive the admin app.

### Dashboard and reporting

- `GET /admin/dashboard`
- `GET /admin/sessions`
- `GET /admin/sessions/{id}`
- `GET /admin/companies`
- `GET /admin/companies/{id}`
- `GET /admin/commerce`
- `GET /admin/calls`
- `GET /admin/calls/{id}`
- `GET /admin/chats`
- `GET /admin/chats/{id}`
- `GET /admin/numbers`
- `GET /admin/numbers/{id}`

### Number management

- `POST /admin/numbers`
- `PATCH /admin/numbers/{id}`
- `DELETE /admin/numbers/{id}`
- `POST /admin/numbers/{id}/connect-sync`

### Chats workflow

- `POST /admin/chats/{id}/status`
- `POST /admin/chats/{id}/reply`
- `POST /admin/chats/{id}/workflow`
- `POST /admin/chats/{id}/typing`
- `GET /admin/chats/{id}/suggestions`
- `POST /admin/chats/availability`
- `GET /admin/chats/alerts`

### Settings and helpers

- `GET /admin/settings`
- `POST /admin/settings`
- `GET /admin/settings/export`
- `POST /admin/settings/import`
- `POST /admin/openai/models`
- `GET /admin/connect-readiness`
- `GET /admin/connect/resources`
- `GET /admin/connect/contact-flows`
- `POST /admin/connect/contact-flows`
- `GET /admin/connect/queue-flows`
- `GET /admin/connect/queues`
- `POST /admin/connect/phone-numbers/search`
- `POST /admin/connect/phone-numbers/claim`
- `POST /admin/connect/phone-numbers/sync`
- `GET /admin/connect/calls/import-status`
- `POST /admin/connect/calls/import`
- `GET /admin/reporting-segments`
- `POST /admin/reporting-segments`
- `DELETE /admin/reporting-segments/{id}`
- `POST /admin/privacy/purge`
- `POST /admin/enrichment/test`
- `GET /admin/sample-data`
- `POST /admin/sample-data`
- `DELETE /admin/sample-data`

## Notes for extension work

If I am extending the plugin, I want REST additions to follow the same basic pattern:

1. capability checks on admin routes
2. sanitisation close to the request boundary
3. simple payload shapes
4. predictable naming under the same namespace
5. no speculative endpoints that are not yet wired into a real feature

The chatbot-related and Connect-operational routes are still part of an active implementation area, so I do not yet treat their exact runtime contract as frozen.
