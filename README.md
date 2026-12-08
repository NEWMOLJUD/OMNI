# OMNI Send Standard — v0.0.1

A unified standard for sending messages over any channel (SMS, WhatsApp, email,
and others) through a single HTTP endpoint and a single JSON body.

The key words **MUST**, **MUST NOT**, **SHOULD**, **SHOULD NOT**, and **MAY** in
this document are to be interpreted as described in
[RFC 2119](https://www.rfc-editor.org/rfc/rfc2119).

## 1. Overview

- One endpoint to send: `POST /send`.
- Two read-only endpoints to discover what can be sent: `GET /channels` and
  `GET /templates`.
- One header with meaning: `Authorization: Bearer <token>`.
- One direct answer: the response to `POST /send` says whether the message was
  sent or what went wrong. There is no queue and no status to check later.
- One JSON body that describes the recipient, the channel, and the content.
- Any kind of recipient: a phone number, an email address, or whatever else the
  channel uses.

Everything about the message lives in the body. Switching channel means changing
the value of one field (`format`), not calling a different endpoint.

## 2. Endpoints

| Method | Path         | Purpose |
|--------|--------------|---------|
| `POST` | `/send`      | Send one message to one recipient. |
| `GET`  | `/channels`  | List the channels available to the caller (see [8.1](#81-get-channels)). |
| `GET`  | `/templates` | List the templates available to the caller (see [8.2](#82-get-templates)). |

A server implementing this standard MUST expose all three paths with the methods
above. Sections 4 to 7 describe `POST /send`; section 8 describes the two
discovery endpoints.

## 3. Authentication

Every endpoint in this standard is authenticated the same way, with a bearer
token:

```
Authorization: Bearer <token>
```

- The `Authorization` header is the **only** header that carries meaning in this
  standard.
- A server MUST NOT require any other custom header. The channel, the account,
  the template, and every other option are always sent in the body of
  `POST /send`, or in the query string of the `GET` endpoints.
- The token identifies the caller. How tokens are issued and which sender
  identity (phone number, WhatsApp account, etc.) a token maps to is defined by
  the server.
- A request with a missing, malformed, or invalid token MUST be rejected with
  `401` (see [Errors](#72-errors)).

`Content-Type: application/json` is transport metadata, not part of the message.
Clients SHOULD send it on `POST /send`; servers MUST parse the body as JSON
whether or not it is present.

## 4. Request body

The body of `POST /send` MUST be a single JSON object encoded in UTF-8.

| Field      | Type   | Required          | Description |
|------------|--------|-------------------|-------------|
| `to`       | string | yes               | Recipient address. Its shape depends on the channel: a phone number, an email address, or any other identifier the channel uses. |
| `format`   | string | yes               | Delivery channel, in lowercase (for example `"sms"`, `"whatsapp"`, `"email"`). |
| `text`     | string | exactly one of `text` / `template` | Literal message content. May contain placeholders. |
| `template` | string | exactly one of `text` / `template` | Name of a template previously registered for the channel. |
| `vars`     | object | no                | Values for the placeholders: a map of string keys to string values. |

Every request carries either a `text` or a `template`: always one of them, never
both, never neither (see [4.3](#43-text-and-template)).

### 4.1 `to`

`to` identifies the recipient. This standard does not restrict it to one kind of
address: it can be a phone number, an email address, a username, a chat ID, or
anything else a channel uses to reach someone. The value of `format` decides how
`to` is interpreted.

| `format`   | `to` is                     | Example                 |
|------------|-----------------------------|-------------------------|
| `sms`      | a phone number              | `"11983331701"`         |
| `whatsapp` | a phone number              | `"11983331701"`         |
| `email`    | an email address            | `"mateus@example.com"`  |
| other      | whatever the channel defines | `"@mateus"`, `"84512"` |

Rules that apply to every channel:

- `to` is always a non-empty JSON string, never a number, even when it contains
  only digits.
- The server MUST validate `to` against the channel given in `format` and reject
  a value that channel cannot deliver to with `invalid_recipient`.
- Each request has exactly one recipient. To reach several recipients, send one
  request per recipient.

Rules for phone-based channels (`sms`, `whatsapp`):

- `to` MUST contain digits only: no `+`, spaces, dashes, or parentheses.
- Clients SHOULD send the full international number (E.164 without the leading
  `+`, for example `"5511983331701"`).
- A server MAY accept national numbers (for example `"11983331701"`) and apply a
  default country code. A server that does so MUST document which one.

Rules for `email`:

- `to` MUST be a single email address in `local-part@domain` form (for example
  `"mateus@example.com"`), without a display name.

A server that adds a channel MUST document the shape of `to` it expects for that
channel.

### 4.2 `format`

`format` selects the channel the message is delivered through.

| Value      | Channel  |
|------------|----------|
| `sms`      | SMS      |
| `whatsapp` | WhatsApp |
| `email`    | Email    |

The list is open: a server MAY support additional values (for example
`telegram` or `push`), and is not required to support every value above. Values
MUST be lowercase. A server MUST reject a value it does not support with
`unsupported_format`.

The values a server actually supports are listed by
[`GET /channels`](#81-get-channels).

### 4.3 `text` and `template`

A request MUST contain **exactly one** of `text` and `template`:

- `text` — the message content is sent inline (see
  [Text message](#61-text-message)).
- `template` — the message content comes from a template stored on the server or
  on the channel provider (see [Template message](#62-template-message)).

The two fields are mutually exclusive, and one of them is always required:

| `text`  | `template` | Result |
|---------|------------|--------|
| present | absent     | Valid: text message. |
| absent  | present    | Valid: template message. |
| present | present    | Rejected with `invalid_request`. |
| absent  | absent     | Rejected with `invalid_request`. |

A field set to `null` or to an empty string counts as absent. A server MUST NOT
pick one of the two fields and silently ignore the other.

### 4.4 Unknown fields

A server MUST ignore fields it does not recognize. This lets future versions of
this standard add optional fields without breaking existing servers.

## 5. Variables

Placeholders let one message body be reused with different values.

### 5.1 Syntax

A placeholder is a key wrapped in double curly braces, with no whitespace:

```
{{key}}
```

- A key MUST match `[A-Za-z0-9_]+`.
- Keys may be positional (`{{1}}`, `{{2}}`) or named (`{{name}}`, `{{code}}`).
- Keys are case-sensitive.
- Text that does not match this syntax (for example `{{ 1 }}` or `{1}`) is not a
  placeholder and is sent unchanged.

### 5.2 `vars`

`vars` is a JSON object mapping each key to its value:

```json
{
    "1": "Mateus",
    "2": "12345"
}
```

- Keys are always JSON strings, including positional ones (`"1"`, not `1`).
- Values MUST be strings.
- `vars` MAY be omitted when the content has no placeholders.

### 5.3 Substitution rules

- Each placeholder is replaced by the value of the matching key in `vars`.
- Substitution is literal and done in a single pass: a value that itself
  contains `{{...}}` is **not** expanded again.
- The same placeholder MAY appear more than once; every occurrence is replaced.
- A placeholder with no matching key in `vars` MUST cause the request to be
  rejected with `missing_variable`. A server MUST NOT deliver a message with an
  unresolved placeholder.
- Keys in `vars` that are not used by the content MUST be ignored.

## 6. Message types

### 6.1 Text message

The content is sent inline in `text`. The server resolves the placeholders and
delivers the result through the channel given in `format`.

```json
{
    "to": "11983331701",
    "format": "sms",
    "text": "Hello {{1}} please confirm the code {{2}} on the platform",
    "vars": {
        "1": "Mateus",
        "2": "12345"
    }
}
```

Delivered message:

```
Hello Mateus please confirm the code 12345 on the platform
```

### 6.2 Template message

The content is identified by name in `template`. The template MUST already be
registered for the channel given in `format`; the same name MAY exist
independently on different channels.

```json
{
    "to": "11983331701",
    "format": "whatsapp",
    "template": "confirm-number",
    "vars": {
        "1": "Mateus",
        "2": "12345"
    }
}
```

- `vars` supplies the values for the template's placeholders, following the
  rules in [Variables](#5-variables).
- When the template is rendered by the channel provider (as with WhatsApp
  approved templates), the server forwards `vars` to the provider instead of
  rendering the text itself.
- A template name that does not exist for the given `format` MUST be rejected
  with `template_not_found`.
- The templates a caller can use are listed by
  [`GET /templates`](#82-get-templates).

## 7. Responses

Every response body is a JSON object.

### 7.1 Success

`POST /send` is synchronous. The server sends the message while the request is
open and answers only when it knows the outcome. A message that was sent is
answered with `200 OK`:

```json
{
    "id": "msg_01HZX3K9Q2",
    "status": "sent"
}
```

| Field    | Type   | Description |
|----------|--------|-------------|
| `id`     | string | Unique identifier of the message, assigned by the server. |
| `status` | string | Always `"sent"`: the message was handed to the channel and the channel provider accepted it. |

Every request ends in exactly one of two outcomes: `200` (the message was sent)
or an error (see [7.2](#72-errors)). There is no intermediate state.

- The server MUST attempt the send before answering, and MUST NOT answer `200`
  unless the channel provider accepted the message.
- The server MUST NOT queue the message, store it to send later, or retry it in
  the background after answering. Whether to send again after an error is the
  client's decision.

`sent` means the channel provider took the message. It does not mean the
recipient received or read it: delivery and read receipts are outside the scope
of this version.

### 7.2 Errors

A rejected request, on any endpoint, is answered with a `4xx` or `5xx` status
and this body:

```json
{
    "error": {
        "code": "missing_variable",
        "message": "No value provided for placeholder {{2}}"
    }
}
```

| Field           | Type   | Description |
|-----------------|--------|-------------|
| `error.code`    | string | Stable, machine-readable code. Clients SHOULD branch on this field. |
| `error.message` | string | Human-readable explanation. Its wording is not stable and MUST NOT be parsed. |

| HTTP status | `error.code`         | When |
|-------------|----------------------|------|
| `400`       | `invalid_json`       | The body is not valid JSON or is not a JSON object. |
| `400`       | `invalid_request`    | A required field is missing or has the wrong type, or `text` and `template` are both present or both absent. |
| `401`       | `unauthorized`       | The bearer token is missing, malformed, or invalid. |
| `404`       | `template_not_found` | `template` does not exist for the given `format`. |
| `422`       | `unsupported_format` | The server does not support the given `format`. |
| `422`       | `invalid_recipient`  | `to` is not a valid address for the given `format`. |
| `422`       | `missing_variable`   | The content has a placeholder with no matching key in `vars`. |
| `429`       | `rate_limited`       | The caller exceeded the server's rate limit. |
| `502`       | `provider_error`     | The channel provider refused or failed the request. The message was not sent. |
| `504`       | `provider_timeout`   | The channel provider did not answer in time. The outcome is unknown. |

An error means the message was **not** sent, with one exception:
`provider_timeout`. In that case the server cannot tell whether the provider
sent the message, so sending the same request again may deliver it twice.

A server MAY define additional error codes. Clients MUST treat an unknown code
according to its HTTP status class (`4xx`: do not retry unchanged; `5xx`: may
retry).

## 8. Discovery

Two read-only endpoints let a client find out what it can send before calling
`POST /send`. Both use the same bearer token, take no request body, and answer
`200 OK` with a JSON object.

- The results are scoped to the token: they list what **this caller** can use.
- The lists are complete. This version has no pagination: the server MUST return every
  item in a single response.
- The lists MUST agree with `POST /send`: anything listed MUST be accepted
  there, and anything not listed MUST be rejected there with
  `unsupported_format` or `template_not_found`.

### 8.1 `GET /channels`

Lists the channels available to the caller.

```
GET /channels
```

Response, `200 OK`:

```json
{
    "channels": [
        {
            "format": "sms",
            "name": "SMS"
        },
        {
            "format": "whatsapp",
            "name": "WhatsApp"
        },
        {
            "format": "email",
            "name": "Email"
        }
    ]
}
```

| Field               | Type   | Description |
|---------------------|--------|-------------|
| `channels`          | array  | One object per available channel. Empty when the caller has none. |
| `channels[].format` | string | The exact value to send in the `format` field of `POST /send`. |
| `channels[].name`   | string | Human-readable name of the channel, for display only. |

### 8.2 `GET /templates`

Lists the templates available to the caller.

```
GET /templates
GET /templates?format=whatsapp
```

| Query parameter | Required | Description |
|-----------------|----------|-------------|
| `format`        | no       | Return only the templates registered for this channel. Without it, templates of every channel are returned. |

Response, `200 OK`:

```json
{
    "templates": [
        {
            "name": "confirm-number",
            "format": "whatsapp",
            "text": "Hello {{1}} please confirm the code {{2}} on the platform",
            "vars": ["1", "2"]
        },
        {
            "name": "confirm-number",
            "format": "email",
            "text": "Hello {{1}}, your confirmation code is {{2}}",
            "vars": ["1", "2"]
        },
        {
            "name": "welcome",
            "format": "sms",
            "text": "Welcome to the platform, {{name}}!",
            "vars": ["name"]
        }
    ]
}
```

| Field                | Type             | Description |
|----------------------|------------------|-------------|
| `templates`          | array            | One object per available template. Empty when there is none. |
| `templates[].name`   | string           | The exact value to send in the `template` field of `POST /send`. |
| `templates[].format` | string           | The channel the template is registered for. |
| `templates[].vars`   | array of strings | The placeholder keys the template uses. Every one of them MUST be supplied in `vars` when sending. Empty when the template has no placeholders. |
| `templates[].text`   | string           | The template content, with its placeholders unresolved. Optional: a server MAY omit it when the content is not available to it. |

- A template is identified by the pair (`format`, `name`). The same `name` on two
  channels appears as two separate entries.
- A `format` filter that matches no template returns an empty `templates` array,
  not an error.
- A `format` filter with a value the server does not support MUST be rejected
  with `unsupported_format`.

## 9. Examples

### 9.1 Text message over SMS

```bash
curl -X POST https://api.example.com/send \
  -H "Authorization: Bearer $OMNI_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "to": "11983331701",
    "format": "sms",
    "text": "Hello {{1}} please confirm the code {{2}} on the platform",
    "vars": {
        "1": "Mateus",
        "2": "12345"
    }
}'
```

Response, `200 OK`:

```json
{
    "id": "msg_01HZX3K9Q2",
    "status": "sent"
}
```

### 9.2 Template message over WhatsApp

```bash
curl -X POST https://api.example.com/send \
  -H "Authorization: Bearer $OMNI_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "to": "11983331701",
    "format": "whatsapp",
    "template": "confirm-number",
    "vars": {
        "1": "Mateus",
        "2": "12345"
    }
}'
```

### 9.3 Template message over email

Only `to` and `format` change; the rest of the body is the same as in 9.2.

```bash
curl -X POST https://api.example.com/send \
  -H "Authorization: Bearer $OMNI_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "to": "mateus@example.com",
    "format": "email",
    "template": "confirm-number",
    "vars": {
        "1": "Mateus",
        "2": "12345"
    }
}'
```

### 9.4 Rejected request

Request with a placeholder that has no value:

```json
{
    "to": "11983331701",
    "format": "sms",
    "text": "Hello {{1}} please confirm the code {{2}} on the platform",
    "vars": {
        "1": "Mateus"
    }
}
```

Response, `422 Unprocessable Content`:

```json
{
    "error": {
        "code": "missing_variable",
        "message": "No value provided for placeholder {{2}}"
    }
}
```

### 9.5 Listing channels and templates

```bash
curl https://api.example.com/channels \
  -H "Authorization: Bearer $OMNI_TOKEN"
```

```bash
curl "https://api.example.com/templates?format=whatsapp" \
  -H "Authorization: Bearer $OMNI_TOKEN"
```

## 10. Versioning and extensibility

- **New channels** are added as new values of `format` and show up in
  `GET /channels`. No new endpoint or header is introduced.
- **New optional fields** MAY be added to the request or response in a later
  version. Servers ignore unknown request fields
  ([4.4](#44-unknown-fields)); clients MUST ignore unknown response fields.
- **Incompatible changes** — removing a field, changing a field's type or
  meaning, or changing the placeholder syntax — require a new major version of
  this standard.
