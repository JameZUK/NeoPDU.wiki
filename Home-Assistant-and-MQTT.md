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
| Statistics, for the inlet and each outlet | Average, lowest and peak power over 24 hours, energy over 24 hours and 7 days, the change on the 24 hours and 7 days before, the trend, and the projected month (with its cost, if you've set a price) |

The energy sensors work in Home Assistant's **Energy** dashboard as they are.

## Statistics

The same figures as the dashboard's (see [Outlets and groups](Outlets-and-groups)), worked out on the PDU every 5
minutes:

| Sensor | Unit | What |
|---|---|---|
| Average power (24 h) | W | The last 24 hours' average |
| Lowest power (24 h) | W | The lowest 1-minute average: the load that never switches off |
| Peak power (24 h) | W | The highest reading |
| Energy (24 h), Energy (7 days) | kWh | Rolling windows, not meters: use the energy sensors above for the Energy dashboard |
| Change on the 24 h before, on the 7 days before | % | `12` is 12 % more than the window before, by average power. Empty without enough history |
| Trend | W/d | How much the daily average rises or falls a day, over the last 30 days. Empty for the first week |
| Projected energy (30 days) | kWh | A 30-day month at the last 7 days' rate |
| Projected cost (30 days) | your currency | Only once a price per kWh and a currency are set (**Settings › General**) |

The inlet's are enabled. Each outlet's are there too but **disabled**, so a 20-outlet PDU doesn't add 200 entities
at once: enable the ones you want under the device's entities in Home Assistant.

The PDU also keeps a year of daily totals (in the UI and the API). They aren't sent over MQTT: Home Assistant keeps
its own long-term statistics of the energy sensors.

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
| `pdu/pdu/inlet/stats`, `pdu/pdu/outlet/<n>/stats` | Statistics: `{"avg_24h":43.9,"min_24h":13.1,"peak_24h":73.4,"energy_24h":1.054,"energy_7d":7.12,"change_24h":6.6,"change_7d":-0.7,"trend":0.12,"month_kwh":30.24,"month_cost":7.56}` (retained; `null` where there isn't the history yet) |

Retained commands are ignored, so a broker replaying an old `OFF` can't switch anything.
