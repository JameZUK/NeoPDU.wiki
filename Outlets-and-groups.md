![The outlets page](images/outlets.png)

## Switching

Every outlet has **On**, **Off** and **Cycle**. Cycle switches the outlet off, waits (10 seconds unless you change
it), and switches it back on.

NeoPDU reads every relay back after switching it, so the state you see is the state the outlet is in, not just the
last command.

In the web interface, **Off** and **Cycle** ask you to confirm. In the API and Home Assistant nothing asks: that's
what [roles and per-outlet permissions](Security-and-sign-in#roles) are for.

## Finding an outlet in the rack

**Identify** (on an outlet's card and page, and on a group) blinks the outlet's LED on the PDU for 30 seconds, so you
can see which socket it is. It switches nothing. **Stop** ends it sooner. In the API it's the action `identify`, with
`seconds` (0 to 600; 0 stops it); in Home Assistant, each outlet and group has an Identify button.

An outlet's LED also blinks while its current is above its warning threshold, as Raritan's firmware does.

## An outlet's page

Click an outlet for its live readings (power, current, voltage, power factor, energy), its history over the last
24 hours and 30 days, and its settings.

![An outlet's page](images/outlet.png)

| Setting | What it does |
|---|---|
| **Name** | Shown everywhere, Home Assistant included |
| **At power-up** | On, off, or as it was, after a power cut. Unset: the PDU's default (Settings › General) |
| **Cycle delay** | How long Cycle keeps it off. Unset: the PDU's default, 10 s |
| **Current warning and critical** | Logs an event, and sends an email if you set that up, when the outlet draws more |
| **Critical outlet** | See below |

## Critical outlets

Some outlets must never go off: usually the network switch the PDU itself is connected to. Switch that off by
mistake and you can't switch it back on.

Mark it **critical**, and NeoPDU:
- refuses **Off** for it, from everywhere (the web interface, the API, Home Assistant, groups);
- still allows **Cycle**, which always turns it back on;
- turns it on at power-up, whatever its power-up setting.

## Groups

A group switches several outlets together: "Rack A", "Lab", "Printers".

- Create groups in **Settings › Outlet groups**. An outlet can be in several groups.
- Switch them from the dashboard, the API or Home Assistant.
- A group is **on** if any of its outlets is on.
- Switching a group on starts its outlets one after another, with the PDU's **power-on delay** between them
  (200 ms unless you change it in Settings › General), so their inrush currents don't add up.
- Cycling a group switches its outlets off, waits, and switches them on again.

## After a power cut

When a relay board loses its supply and comes back, NeoPDU sets its outlets as each one's **At power-up** setting
says (on, off, or as it was), one after another with the power-on delay between them. Critical outlets come on
whatever their setting.

The order is the outlets' numbers, or the order imported from Raritan's settings.

Restarting the controller doesn't count: NeoPDU never switches anything when it starts.

## History

NeoPDU keeps each outlet's power and current:
- every minute for the last 24 hours;
- every 15 minutes for the last 30 days.

The dashboard shows the whole PDU's. The 30 days survive a restart, to 0.1 W and 1 mA. The last 24 hours don't,
because writing them to flash every minute would wear it out.

## The event log

**Events** lists what happened: switching (and who did it), alarms, sign-ins, setting changes and restarts.

![The event log](images/events.png)
