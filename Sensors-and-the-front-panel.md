## External sensors

![The sensors page](images/sensors.png)

The PDU's **Sensor** port takes Raritan's 1-Wire environment sensors: temperature, humidity, air pressure, air flow
and contact closure (door switches, water and smoke detectors).

> [!NOTE]
> Sensor support follows Raritan's own firmware closely, but hasn't been tried with real sensors yet. If you have
> some, please [report how it goes](https://github.com/JameZUK/NeoPDU/discussions).

- **Plug a sensor in** and it shows up within a few seconds.
- **Give it a name and a location.**
- **Thresholds** for measurements: lower and upper, each with a warning and a critical level. Crossing one logs an
  event, can send an email, and shows in Home Assistant.
- **Contacts** have a normal state (open or closed). The other state is an alarm.
- **Unplug a sensor** and it shows as disconnected until you plug it back or forget it.

Air pressure sensors need the site's altitude (Settings › General).

Raritan's sensors use Maxim chips: DS18B20 or DS18S20 for temperature, DS2438 for humidity and the others, DS2406
for contacts.

## The controller

The PDU's own board measures its temperature. NeoPDU sounds an alarm at 20 °C or below, or 65 °C or above
(Raritan's limits). Change them in **Settings › General**.

## The front panel

The display and the two buttons work as they did with Raritan's firmware:

| You see | It means |
|---|---|
| **0.1** then **pdu** | NeoPDU is starting (0.1 is its version) |
| **L1** then a number | The whole PDU's current, in amps. This is the normal view |
| **01** to **08** then a number | An outlet's current, after pressing up or down |
| **---** | That outlet's relay board isn't answering |
| **CbE** | That outlet's relay board has no supply |

- **Up or down** steps through the outlets and back to L1.
- **Both buttons together** switch an outlet's reading between current (A), voltage (V) and power (kW).
- **After 5 seconds** without a press, it goes back to L1.

The System page in the web interface shows what the display shows.

## The beeper

The beeper sounds, continuously, while an alarm stands:
- a relay board has lost its supply;
- the controller is too hot or too cold.

- **Silence** it on the System page, from the API or from Home Assistant. A silenced alarm stays listed until it
  clears.
- **Test** (System page) makes it beep once.
- **Turn it off** altogether in Settings › General. Alarms are still shown and sent.
