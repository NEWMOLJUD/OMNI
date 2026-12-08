# OMNI

A unified standard for sending messages over any channel — SMS, WhatsApp, email,
and others — to any kind of recipient, through a single endpoint:

```
POST /send
Authorization: Bearer <token>
```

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

The full specification is in [STANDARD.md](STANDARD.md).
