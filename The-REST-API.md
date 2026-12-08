Everything the web interface does, it does through NeoPDU's REST API, so scripts can do it too.

![The API page](images/api.png)

**The full reference is on your PDU:** open **API** in the web interface for every call, its parameters and an
example, and try them there. The OpenAPI 3.1 description is at `/api/v1/openapi.json`.

## Tokens

Scripts use an **API token** rather than a password. Make one in **Settings › API tokens**, then send it in a
header:

```
Authorization: Bearer <token>
```

A token has one role:

| Role | Can |
|---|---|
| **Viewer** | Read everything except users, tokens and secrets |
| **Operator** | That, and switch outlets: all of them, or only those you list |
| **Certificate** | Install an HTTPS certificate, and nothing else (for automatic renewal) |

No token can be an administrator. Settings, users and updates need a person, signed in.

## Examples

```sh
PDU=https://pdu.example
TOKEN=$(cat ~/.config/neopdu-token)

# Every outlet, with its state and meters
curl -s -H "Authorization: Bearer $TOKEN" $PDU/api/v1/outlets

# Switch outlet 4 on
curl -s -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
     -d '{"action": "on"}' $PDU/api/v1/outlets/4/actions

# Cycle outlets 4 and 5
curl -s -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
     -d '{"outlets": [4, 5], "action": "cycle"}' $PDU/api/v1/outlets/actions

# The whole PDU's power over the last day
curl -s -H "Authorization: Bearer $TOKEN" "$PDU/api/v1/history/inlet"
```

Actions are `on`, `off` and `cycle`.

## Live updates

`GET /api/v1/stream` is a Server-Sent Events stream: outlet states and meters, alarms and events as they happen.
The web interface uses it, and so can your scripts:

```sh
curl -sN -H "Authorization: Bearer $TOKEN" $PDU/api/v1/stream
```

## What's there

| Area | Calls |
|---|---|
| Outlets | State and meters, switching, cycling, settings, history, statistics |
| Groups | List, switch, cycle, replace |
| The PDU | System state, inlet meters and history, statistics, a year of daily energy, events, the beeper |
| Sensors | Readings, settings, forget |
| Settings | General (with the timezone and the energy price), network, Home Assistant, syslog, email, SSH, certificate |
| Administration | Users, tokens, backup and restore, stock import, firmware updates, restart |
| Sign-in | Passwords, authenticator codes, passkeys |

Errors come back as `{"error": "..."}` with a plain-language message, and the usual status codes (400, 401, 403,
404, 409).
