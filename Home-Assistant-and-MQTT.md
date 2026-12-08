NeoPDU talks to Home Assistant through an MQTT broker, with MQTT discovery: you set it up once on the PDU, and
everything appears in Home Assistant by itself.

![Home Assistant settings](images/home-assistant.png)

## What you get in Home Assistant

One device, the PDU, with:

| For | Entities |
|---|---|
| Each outlet | A switch (or a sensor, if switching isn't allowed), power, current, voltage, power factor and energy sensors, and Cycle and Identify buttons |
| Each group | A switch, Cycle and Identify buttons, and power and current sensors |
| The inlet | The whole PDU's power, current, voltage, power factor, energy and frequency |
| The controller | Its temperature, an alarm, and Silence and Test buttons for the beeper |
| Each external sensor | Its reading and an alarm, or a contact |

The energy sensors work in Home Assistant's **Energy** dashboard as they are.

## Setting it up

You need an MQTT broker, such as Home Assistant's own Mosquitto add-on, and a user on it for the PDU.

In NeoPDU, **Settings › Home Assistant**:
1. **Broker:** its host name and port (1883, or 8883 with TLS).
2. **TLS:** recommended. Paste the broker's CA certificate if it isn't from a public authority.
3. **Username and password** for the broker.
4. **Node ID:** the device's name in topics (`pdu` by default). Give each PDU its own.
5. **Meter updates every:** how often readings are sent (10 s by default). Switching is sent at once.
6. Save. The page shows when it's connected.

## Switching from Home Assistant

Off by default: Home Assistant sees outlets as read-only sensors until you allow switching.

Tick **Allow switching outlets from MQTT and Home Assistant**, and optionally limit it to some outlets (`4-8` or
`1, 3`). The others stay read-only, and so does any group with one of them in it. Critical outlets can still only
be cycled.

## The topics, for other MQTT clients

With the default base topic and node ID (`pdu/pdu`):

| Topic | What |
|---|---|
| `pdu/pdu/status` | `online` or `offline` (retained) |
| `pdu/pdu/outlet/<n>/state` | `{"state":"ON","power":15.1,"current":0.28,...}` (retained) |
| `pdu/pdu/outlet/<n>/set` | Send `ON`, `OFF`, `CYCLE` or `IDENTIFY` (its LED blinks for 30 s), if switching is allowed |
| `pdu/pdu/group/<id>/state` and `/set` | The same for groups |
| `pdu/pdu/inlet/state` | The whole PDU |
| `pdu/pdu/controller/state` | Temperature, alarms, the beeper |
| `pdu/pdu/beeper/set` | `SILENCE` or `TEST` |
| `pdu/pdu/sensor/<id>/state` | An external sensor |

Retained commands are ignored, so a broker replaying an old `OFF` can't switch anything.
