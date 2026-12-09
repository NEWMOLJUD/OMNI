# OMNI Send Standard — v0.2.0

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
- One JSON body that describes the recipient, the channel, and the content, and
  optionally the sender.
- Any kind of recipient: a phone number, an email address, or whatever else the
  channel uses.

Everything about the message lives in the body. Switching channel means changing
the value of one field (`channel`), not calling a different endpoint.

## 2. Endpoints

| Method | Path         | Purpose |
|--------|--------------|---------|
| `POST` | `/send`      | Send one message to one recipient. |
| `GET`  | `/channels`  | List the channels available to the caller and the version of this standard the server implements (see [8.1](#81-get-channels)). |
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

- A server MUST serve every endpoint over HTTPS and MUST NOT accept a token over
  plain HTTP.
- The `Authorization` header is the **only** header that carries meaning in this
  standard.
- A server MUST NOT require any other custom header. The channel, the template,
  and every other option are always sent in the body of `POST /send`, or in the
  query string of the `GET` endpoints.
- The token identifies the caller. How tokens are issued, which sender
  identities (phone numbers, WhatsApp accounts, email addresses, etc.) a token
  may send from, and which of them is the default on each channel is defined by
  the server. A request picks one of them with [`from`](#42-from).
- A request with a missing, malformed, or invalid token MUST be rejected with
  `401` (see [Errors](#72-errors)).

`Content-Type: application/json` is transport metadata, not part of the message.
Clients SHOULD send it on `POST /send`; servers MUST parse the body as JSON
whether or not it is present.

## 4. Request body

The body of `POST /send` MUST be a single JSON object encoded in UTF-8.

| Field             | Type   | Required          | Description |
|-------------------|--------|-------------------|-------------|
| `to`              | string | yes               | Recipient address. Its shape depends on the channel: a phone number, an email address, or any other identifier the channel uses. |
| `from`            | string | no                | Sender address the message is sent from, when the caller has more than one (see [4.2](#42-from)). |
| `channel`         | string | yes               | Delivery channel, in lowercase (for example `"sms"`, `"whatsapp"`, `"email"`). |
| `text`            | string | exactly one of `text` / `template` | Literal message content, as plain text. May contain placeholders. |
| `template`        | string | exactly one of `text` / `template` | Name of a template previously registered for the channel. |
| `subject`         | string | with `text` on `email` | Subject line of an email sent with `text` (see [4.5](#45-subject)). |
| `language`        | string | no                | Language of the template, when the template exists in more than one (see [4.6](#46-language)). |
| `vars`            | object | no                | Values for the placeholders: a map of string keys to string values. |
| `idempotency_key` | string | no                | Key that makes the request safe to send again (see [4.7](#47-idempotency_key)). |

Every request carries either a `text` or a `template`: always one of them, never
both, never neither (see [4.4](#44-text-and-template)).

### 4.1 `to`

`to` identifies the recipient. This standard does not restrict it to one kind of
address: it can be a phone number, an email address, a username, a chat ID, or
anything else a channel uses to reach someone. The value of `channel` decides
how `to` is interpreted.

| `channel`  | `to` is                      | Example                  |
|------------|------------------------------|--------------------------|
| `sms`      | a phone number               | `"+5511983331701"`       |
| `whatsapp` | a phone number               | `"+5511983331701"`       |
| `email`    | an email address             | `"mateus@example.com"`   |
| other      | whatever the channel defines | `"@mateus"`, `"84512"`   |

Rules that apply to every channel:

- `to` is always a non-empty JSON string, never a number, even when it contains
  only digits.
- The server MUST validate `to` against the channel given in `channel` and
  reject a value that channel cannot deliver to with `invalid_recipient`.
- Each request has exactly one recipient. To reach several recipients, send one
  request per recipient.

Rules for phone-based channels (`sms`, `whatsapp`):

- `to` MUST be a full international number in
  [E.164](https://www.itu.int/rec/T-REC-E.164) form: a leading `+`, the country
  code, and the national number, digits only after the `+` (for example
  `"+5511983331701"`). No spaces, dashes, or parentheses.
- A server MUST reject any other shape with `invalid_recipient`. In particular
  it MUST NOT accept a national number and guess the country code: the same
  request has to reach the same recipient on every server.

Rules for `email`:

- `to` MUST be a single email address in `local-part@domain` form (for example
  `"mateus@example.com"`), without a display name.

A server that adds a channel MUST document the shape of `to` it expects for that
channel.

### 4.2 `from`

`from` identifies the sender: the address the message is sent from. It is
optional, and it lets a caller that owns several sender identities on the same
channel choose one per request.

Like `to`, the value of `channel` decides how `from` is interpreted:

| `channel`  | `from` is                    | Example                  |
|------------|------------------------------|--------------------------|
| `sms`      | a phone number               | `"+551140028922"`        |
| `whatsapp` | a phone number               | `"+551140028922"`        |
| `email`    | an email address             | `"sales@example.com"`    |
| other      | whatever the channel defines | `"@example"`, `"84512"`  |

- When `from` is absent, the server uses the caller's default sender for the
  channel. A request without `from` behaves exactly as in v0.1.0.
- When present, `from` is a non-empty JSON string and follows the same shape
  rules as `to` on that channel: E.164 on `sms` and `whatsapp`, a single
  `local-part@domain` address without a display name on `email`. A server that
  adds a channel MUST document the shape of `from` it expects for it.
- `from` MUST be one of the senders the caller may use on the given `channel`,
  as listed by [`GET /channels`](#81-get-channels). A server MUST reject a
  `from` that is malformed for the channel, or that the caller may not use on
  it, with `invalid_sender`.
- A server MUST NOT replace `from` with another sender, and MUST NOT fall back
  to the default sender when it cannot send from the one requested.
- `from` does not replace `channel`: `channel` is required whether or not `from`
  is present.

A server MAY deliver through a different provider or platform depending on
`from`: two senders on the same channel can be served by two different
providers. Which provider serves which sender is defined by the server and is
not visible in this standard; the request, the response, and the errors are the
same whichever one is used.

On channels where templates belong to a sender (WhatsApp approved templates are
registered per account), the template MUST exist for the sender the message is
sent from; otherwise the request is rejected with `template_not_found`.

### 4.3 `channel`

`channel` selects the channel the message is delivered through.

| Value      | Channel  |
|------------|----------|
| `sms`      | SMS      |
| `whatsapp` | WhatsApp |
| `email`    | Email    |

The list is open: a server MAY support additional values (for example
`telegram` or `push`), and is not required to support every value above. Values
MUST be lowercase. A server MUST reject a value it does not support with
`unsupported_channel`.

The values a server actually supports are listed by
[`GET /channels`](#81-get-channels).

### 4.4 `text` and `template`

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

### 4.5 `subject`

`subject` is the subject line of an email. It exists only for text messages on
the `email` channel:

| `channel` | Content    | `subject` |
|-----------|------------|-----------|
| `email`   | `text`     | Required and non-empty. |
| `email`   | `template` | MUST be absent: the subject is part of the template. |
| any other | any        | MUST be absent. |

- A request that breaks this table MUST be rejected with `invalid_request`.
- `subject` MAY contain placeholders; they follow the rules in
  [Variables](#5-variables).
- `text` on the `email` channel is the plain-text body of the email. An email
  with HTML content is sent with a template.

### 4.6 `language`

Some channels register the same template name once per language (WhatsApp
approved templates are the common case). `language` selects which one to send.

- `language` is the language code exactly as listed in
  [`GET /templates`](#82-get-templates) (for example `"pt_BR"` or `"en"`).
- When the template exists in a single language, `language` MAY be omitted.
- When the template exists in more than one language and `language` is absent,
  the server MUST reject the request with `invalid_request`. It MUST NOT pick a
  language on its own.
- A `language` the template is not registered in MUST be rejected with
  `template_not_found`.
- `language` MUST be absent when the request carries `text`; otherwise the
  request is rejected with `invalid_request`.

### 4.7 `idempotency_key`

`POST /send` has a side effect that cannot be undone, and a client does not
always learn the outcome: the connection can drop before the response arrives,
or the server can answer `provider_timeout`. `idempotency_key` lets the client
send the same request again without the risk of delivering the message twice.

- `idempotency_key` is a string of 1 to 255 characters chosen by the client,
  unique per message (a UUID is a good choice).
- Keys are scoped to the caller: the same key used with two different tokens
  identifies two different messages.
- A server MUST support `idempotency_key` and MUST remember each recorded key
  for at least 24 hours.

A key is **recorded** from the moment the server starts the send, and stays
recorded if the request ends in `200` or in `provider_timeout`. A request that
ends in any other error did not send anything and leaves the key unrecorded, so
the client can correct the request and reuse the key.

When a request arrives with a recorded key, the server MUST NOT attempt a new
send. It answers as follows:

| State of the original request | Answer to the repeated request |
|-------------------------------|--------------------------------|
| Ended in `200`                | The same `200` body, with the same `id`. |
| Ended in `provider_timeout`   | The same `provider_timeout` error. |
| Still in progress             | `409` with `request_in_progress`. |

A request that reuses a recorded key with a different body MUST be rejected with
`409` and `idempotency_conflict`.

After `provider_timeout` the outcome stays unknown, and repeating the key never
sends again. A client that prefers a possible duplicate over a possible loss
sends the message again with a **new** key.

A request without `idempotency_key` is always treated as a new message.

### 4.8 Unknown fields

A server MUST reject a request that contains a field it does not recognize, or
a field that does not apply to the request (see [4.5](#45-subject) and
[4.6](#46-language)), with `invalid_request`. The error message SHOULD name the
field.

`POST /send` cannot be undone, so a server never guesses: a field it would have
to ignore could change who receives the message, when, or how. A client
that wants to use a field added by a later version of this standard first checks
the version the server implements (see
[Versioning](#10-versioning-and-extensibility)).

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
- To send a literal `{{`, write `\{{`. The server removes the backslash and does
  not treat what follows as a placeholder: `\{{name}}` is delivered as
  `{{name}}`. (Inside a JSON string the backslash is itself escaped:
  `"\\{{name}}"`.)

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

These rules apply to `text`, to `subject`, and to templates rendered by the
server.

- Each placeholder is replaced by the value of the matching key in `vars`.
- Substitution is literal and done in a single pass: a value that itself
  contains `{{...}}` is **not** expanded again.
- The same placeholder MAY appear more than once; every occurrence is replaced.
- A placeholder with no matching key in `vars` MUST cause the request to be
  rejected with `missing_variable`. A server MUST NOT deliver a message with an
  unresolved placeholder.
- Keys in `vars` that are not used by the content MUST be ignored.

### 5.4 Templates with several components

On some channels a template is more than one block of text. A WhatsApp approved
template, for example, has a header, a body, and buttons, and each component
numbers its own parameters from `{{1}}`. `vars` stays a single flat map, so the
server MUST give every parameter of a template a key that is unique within that
template:

- Parameters of the body keep their own keys (`1`, `2`, `name`).
- Parameters of any other component are prefixed with the component name and an
  underscore: `header_1`, `button_1`, `footer_1`. When a template has several
  buttons with parameters, the prefix carries the position of the button:
  `button1_1`, `button2_1`.
- A media parameter (an image, document, or video in the header) is a key like
  any other, named after the component and the kind of media (`header_image`,
  `header_document`, `header_video`); its value is the HTTPS URL of the media.

The keys a template expects are listed in `templates[].vars` by
[`GET /templates`](#82-get-templates). The server translates them back to the
shape the provider expects when it forwards the message.

## 6. Message types

### 6.1 Text message

The content is sent inline in `text`. The server resolves the placeholders and
delivers the result through the channel given in `channel`.

```json
{
    "to": "+5511983331701",
    "channel": "sms",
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

A channel can restrict when a text message is allowed. WhatsApp, for example,
accepts free text only inside the 24-hour window that opens when the recipient
last wrote to the sender; outside it, only an approved template can be sent. A
text message the channel does not allow at that moment is rejected with
`provider_rejected` (see [Errors](#72-errors)). A server that knows the
restriction beforehand SHOULD reject the request without calling the provider.

### 6.2 Template message

The content is identified by name in `template`. The template MUST already be
registered for the channel given in `channel`; the same name MAY exist
independently on different channels, and in several languages on the same
channel (see [4.6](#46-language)).

```json
{
    "to": "+5511983331701",
    "channel": "whatsapp",
    "template": "confirm-number",
    "language": "pt_BR",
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
  rendering the text itself. The server MUST still reject a request that lacks
  one of the keys listed for the template with `missing_variable`.
- A template name that does not exist for the given `channel` MUST be rejected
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

| HTTP status | `error.code`           | When | Message sent? |
|-------------|------------------------|------|---------------|
| `400`       | `invalid_json`         | The body is not valid JSON or is not a JSON object. | No |
| `400`       | `invalid_request`      | A required field is missing or has the wrong type, a field is unknown or does not apply to the request, or `text` and `template` are both present or both absent. | No |
| `401`       | `unauthorized`         | The bearer token is missing, malformed, or invalid. | No |
| `409`       | `request_in_progress`  | A request with the same `idempotency_key` is still being processed. | See the original request |
| `409`       | `idempotency_conflict` | The `idempotency_key` was already used with a different body. | No |
| `422`       | `unsupported_channel`  | The server does not support the given `channel`. | No |
| `422`       | `invalid_recipient`    | `to` is not a valid address for the given `channel`. | No |
| `422`       | `invalid_sender`       | `from` is not a valid address for the given `channel`, or is not a sender the caller may use on it. | No |
| `422`       | `template_not_found`   | `template` does not exist for the given `channel` and `language`. | No |
| `422`       | `missing_variable`     | The content has a placeholder with no matching key in `vars`. | No |
| `422`       | `provider_rejected`    | The channel provider refused this message and would refuse it again: the recipient cannot be reached on the channel, the channel does not allow this content now (see [6.1](#61-text-message)), the template is paused, and similar cases. | No |
| `429`       | `rate_limited`         | The caller exceeded the server's rate limit. | No |
| `500`       | `internal_error`       | The server failed before handing the message to the provider. | No |
| `502`       | `provider_error`       | The channel provider failed for a reason that is not about this message: it is unavailable, overloaded, or answered with an error of its own. | No |
| `504`       | `provider_timeout`     | The channel provider did not answer in time. | Unknown |

A server MUST tell a refusal apart from a failure: `provider_rejected` when
sending the same request again cannot work, `provider_error` when it can. A
server that cannot classify a provider answer MUST use `provider_error`.

A server MAY define additional error codes, and MUST give each one a status of
the right class (see [7.3](#73-retrying)).

### 7.3 Retrying

The status class tells a client whether sending the same request again can
help:

- **`4xx`** — the request itself is the problem. The client MUST NOT send it
  again unchanged. The exceptions are `429`, which the client retries after
  waiting, and `request_in_progress`, which the client retries to learn the
  outcome of the original request.
- **`5xx`** — the request was fine and something failed on the way. The client
  MAY send it again.

An error means the message was **not** sent, with one exception:
`provider_timeout`. In that case the server cannot tell whether the provider
sent the message, so a new send may deliver it twice. The same doubt exists when
the client gets no response at all.

A client that may send a request more than once SHOULD set an
[`idempotency_key`](#47-idempotency_key). With it, sending again is always safe:
the server never delivers the same key twice.

Clients MUST treat an unknown `error.code` according to its HTTP status class.

## 8. Discovery

Two read-only endpoints let a client find out what it can send before calling
`POST /send`. Both use the same bearer token, take no request body, and answer
`200 OK` with a JSON object.

- The results are scoped to the token: they list what **this caller** can use.
- The lists are complete. This version has no pagination: the server MUST return
  every item in a single response.
- The lists MUST agree with the server's own validation in `POST /send`: a
  listed channel MUST NOT be rejected there with `unsupported_channel`, a listed
  sender MUST NOT be rejected with `invalid_sender`, a listed template MUST NOT
  be rejected with `template_not_found`, and anything not listed MUST be
  rejected with the matching one of those three codes.
- Being listed is not a promise that every send succeeds. The channel provider
  can still refuse a particular message (see `provider_rejected` in
  [7.2](#72-errors)).

### 8.1 `GET /channels`

Lists the channels available to the caller and the version of this standard the
server implements.

```
GET /channels
```

Response, `200 OK`:

```json
{
    "version": "0.2.0",
    "channels": [
        {
            "channel": "sms",
            "name": "SMS",
            "from": ["+551140028922"]
        },
        {
            "channel": "whatsapp",
            "name": "WhatsApp",
            "from": ["+551140028922"]
        },
        {
            "channel": "email",
            "name": "Email",
            "from": ["sales@example.com", "support@example.com"]
        }
    ]
}
```

| Field                | Type   | Description |
|----------------------|--------|-------------|
| `version`            | string | The version of this standard the server implements, without the leading `v` (see [Versioning](#10-versioning-and-extensibility)). |
| `channels`           | array  | One object per available channel. Empty when the caller has none. |
| `channels[].channel` | string | The exact value to send in the `channel` field of `POST /send`. |
| `channels[].name`    | string | Human-readable name of the channel, for display only. |
| `channels[].from`    | array of strings | The senders the caller may use on the channel: the exact values accepted in the `from` field of `POST /send`. Never empty. The first one is the default, used when a request has no `from`. |

### 8.2 `GET /templates`

Lists the templates available to the caller.

```
GET /templates
GET /templates?channel=whatsapp
```

| Query parameter | Required | Description |
|-----------------|----------|-------------|
| `channel`       | no       | Return only the templates registered for this channel. Without it, templates of every channel are returned. |

Response, `200 OK`:

```json
{
    "templates": [
        {
            "name": "confirm-number",
            "channel": "whatsapp",
            "language": "pt_BR",
            "text": "Hello {{1}} please confirm the code {{2}} on the platform",
            "vars": ["1", "2"]
        },
        {
            "name": "confirm-number",
            "channel": "email",
            "subject": "Your confirmation code",
            "text": "Hello {{1}}, your confirmation code is {{2}}",
            "vars": ["1", "2"]
        },
        {
            "name": "welcome",
            "channel": "sms",
            "text": "Welcome to the platform, {{name}}!",
            "vars": ["name"]
        }
    ]
}
```

| Field                  | Type             | Description |
|------------------------|------------------|-------------|
| `templates`            | array            | One object per available template. Empty when there is none. |
| `templates[].name`     | string           | The exact value to send in the `template` field of `POST /send`. |
| `templates[].channel`  | string           | The channel the template is registered for. |
| `templates[].language` | string           | The exact value to send in the `language` field of `POST /send`. Present when the channel registers templates per language; absent otherwise. |
| `templates[].vars`     | array of strings | The keys the template expects, for all of its components (see [5.4](#54-templates-with-several-components)). Every one of them MUST be supplied in `vars` when sending. Empty when the template has no placeholders. |
| `templates[].subject`  | string           | The subject line of an `email` template, with its placeholders unresolved. Optional. |
| `templates[].text`     | string           | The template content, with its placeholders unresolved. Optional: a server MAY omit it when the content is not available to it. |

- A template is identified by (`channel`, `name`, `language`). The same `name`
  on two channels, or in two languages, appears as separate entries.
- A `channel` filter that matches no template returns an empty `templates`
  array, not an error.
- A `channel` filter with a value the server does not support MUST be rejected
  with `unsupported_channel`.

## 9. Examples

### 9.1 Text message over SMS

```bash
curl -X POST https://api.example.com/send \
  -H "Authorization: Bearer $OMNI_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "to": "+5511983331701",
    "channel": "sms",
    "text": "Hello {{1}} please confirm the code {{2}} on the platform",
    "vars": {
        "1": "Mateus",
        "2": "12345"
    },
    "idempotency_key": "7f1c2d9e-4b7a-4a51-9d0e-3c5b8a6f2e10"
}'
```

Response, `200 OK`:

```json
{
    "id": "msg_01HZX3K9Q2",
    "status": "sent"
}
```

Sending the exact same request again returns the same response and does not
send a second SMS.

### 9.2 Template message over WhatsApp

```bash
curl -X POST https://api.example.com/send \
  -H "Authorization: Bearer $OMNI_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "to": "+5511983331701",
    "channel": "whatsapp",
    "template": "confirm-number",
    "language": "pt_BR",
    "vars": {
        "1": "Mateus",
        "2": "12345"
    }
}'
```

### 9.3 Template message over email

The subject and the body come from the template. Compared with 9.2, only `to`
and `channel` change, and `language` is dropped because this template exists in
a single language.

```bash
curl -X POST https://api.example.com/send \
  -H "Authorization: Bearer $OMNI_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "to": "mateus@example.com",
    "channel": "email",
    "template": "confirm-number",
    "vars": {
        "1": "Mateus",
        "2": "12345"
    }
}'
```

### 9.4 Text message over email

A text message on the `email` channel carries its own `subject`.

```bash
curl -X POST https://api.example.com/send \
  -H "Authorization: Bearer $OMNI_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "to": "mateus@example.com",
    "channel": "email",
    "subject": "Your confirmation code",
    "text": "Hello {{1}}, your confirmation code is {{2}}",
    "vars": {
        "1": "Mateus",
        "2": "12345"
    }
}'
```

### 9.5 Rejected request

Request with a placeholder that has no value:

```json
{
    "to": "+5511983331701",
    "channel": "sms",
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

### 9.6 Message refused by the provider

Free text over WhatsApp to a recipient who has not written in the last 24 hours:

```json
{
    "to": "+5511983331701",
    "channel": "whatsapp",
    "text": "Hello Mateus, your order has shipped"
}
```

Response, `422 Unprocessable Content`:

```json
{
    "error": {
        "code": "provider_rejected",
        "message": "WhatsApp only accepts a template outside the 24-hour window"
    }
}
```

### 9.7 Choosing the sender

The same channel, two senders. Each request names its sender in `from`; the
server MAY deliver each one through a different provider, and the caller does
not need to know which.

```json
{
    "to": "mateus@example.com",
    "from": "sales@example.com",
    "channel": "email",
    "subject": "Your quote",
    "text": "Hello {{name}}, your quote is ready",
    "vars": {
        "name": "Mateus"
    }
}
```

```json
{
    "to": "mateus@example.com",
    "from": "support@example.com",
    "channel": "email",
    "subject": "Your ticket",
    "text": "Hello {{name}}, your ticket was answered",
    "vars": {
        "name": "Mateus"
    }
}
```

Both are answered with `200 OK`. Without `from`, the message is sent from the
caller's default sender for the channel.

A `from` the caller may not use is rejected. Request:

```json
{
    "to": "mateus@example.com",
    "from": "billing@example.com",
    "channel": "email",
    "subject": "Your invoice",
    "text": "Hello Mateus, your invoice is attached"
}
```

Response, `422 Unprocessable Content`:

```json
{
    "error": {
        "code": "invalid_sender",
        "message": "billing@example.com is not a sender available on the email channel"
    }
}
```

### 9.8 Listing channels and templates

```bash
curl https://api.example.com/channels \
  -H "Authorization: Bearer $OMNI_TOKEN"
```

```bash
curl "https://api.example.com/templates?channel=whatsapp" \
  -H "Authorization: Bearer $OMNI_TOKEN"
```

## 10. Versioning and extensibility

This standard is versioned as `MAJOR.MINOR.PATCH`. A server reports the version
it implements in the `version` field of [`GET /channels`](#81-get-channels).

- **New channels** are added as new values of `channel` and show up in
  `GET /channels`. No new endpoint or header is introduced.
- **New optional fields** MAY be added to the request or response in a later
  version. Clients MUST ignore unknown response fields. Servers reject unknown
  request fields ([4.8](#48-unknown-fields)), so a client uses a new request
  field only with a server whose `version` defines it.
- **Incompatible changes** — removing or renaming a field, changing a field's
  type or meaning, or changing the placeholder syntax — require a new major
  version of this standard. While the major version is `0` the standard is
  still a draft, and a new minor version MAY be incompatible with the previous
  one.

## 11. Changes from v0.1.0

v0.2.0 is compatible with v0.1.0: a request that is valid in v0.1.0 is valid in
v0.2.0 and means the same.

- New optional `from` field, to choose the sender of a message when the caller
  has more than one on a channel ([4.2](#42-from)). A server MAY route to a
  different provider depending on it.
- New `invalid_sender` error (`422`).
- `GET /channels` lists the senders available on each channel in
  `channels[].from`.
- Sections 4.2 to 4.7 of v0.1.0 are renumbered 4.3 to 4.8.

## 12. Changes from v0.0.1

v0.1.0 is not compatible with v0.0.1.

- The `format` field is renamed to `channel`, in the body of `POST /send`, in
  the query string of `GET /templates`, and in both discovery responses.
  `unsupported_format` becomes `unsupported_channel`.
- Phone numbers MUST be in E.164 form with the leading `+`. National numbers and
  server-side default country codes are no longer allowed.
- New `subject` field, required for text messages on the `email` channel.
- New `language` field, for templates registered in more than one language.
- New `idempotency_key` field, with the `request_in_progress` and
  `idempotency_conflict` errors.
- Templates with several components expose all their parameters as one flat set
  of keys ([5.4](#54-templates-with-several-components)).
- Unknown request fields are rejected with `invalid_request` instead of being
  ignored.
- `provider_error` is split in two: `provider_rejected` (`422`, do not retry)
  and `provider_error` (`502`, may retry). New `internal_error` (`500`).
- `template_not_found` moves from `404` to `422`.
- Discovery lists must agree with the server's own validation, without
  promising that the provider accepts every send.
- `GET /channels` reports the `version` the server implements.
- HTTPS is required.
- A literal `{{` can be sent as `\{{`.
