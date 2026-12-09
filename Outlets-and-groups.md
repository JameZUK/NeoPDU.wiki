![The outlets page](images/outlets.png)

## The dashboard's outlets

The dashboard shows the outlets as **Tiles** or as a **List** (the switch above them; your browser remembers it).
- **Tiles**: an outlet's name and switch, its power and current, and its last 24 hours as a sparkline.
- **List**: one row per outlet with aligned columns. On a wide screen it adds the power factor, the average over the
  chart's range and the outlet's share of the PDU's energy. With more than ten outlets the rows split into two
  columns side by side (1-10 and 11-20 on a 20-outlet PDU, its two relay boards).

![The outlets as a list](images/outlets-list.png)

Every sparkline has the same scale, so a busy outlet looks busier than a quiet one. **⋯** beside an outlet has
**Identify**, **Cycle** and its page.

## Switching

Every outlet has **On**, **Off** and **Cycle**. Cycle switches the outlet off, waits (10 seconds unless you change
it), and switches it back on.

NeoPDU reads every relay back after switching it, so the state you see is the state the outlet is in, not just the
last command.

In the web interface, **Off** and **Cycle** ask you to confirm. In the API and Home Assistant nothing asks: that's
what [roles and per-outlet permissions](Security-and-sign-in#roles) are for.

## Finding an outlet in the rack

**Identify** (under an outlet's **⋯**, on its page, and on a group) blinks the outlet's LED on the PDU for 30 seconds, so you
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

The 30 days survive a restart, to 0.1 W and 1 mA. The last 24 hours don't: writing them to the flash every minute
would mean 15 times as many history writes, for little gain.

The dashboard's chart shows the whole PDU over the last hour, 24 hours, 7 days or 30 days. **Outlets** stacks each
outlet's power under the total, so you see which outlet draws what. The legend under the chart hides or shows one.
Each outlet keeps its colour. On a PDU with more than eight outlets in use, the seven busiest of the last week have
their own colours and the rest are added up as "Other". The gap between the stack and the total is what the PDU
measures at its inlet but no outlet does: its own use, mostly.

## Statistics

![The last 30 days: energy per day, the trend, comparisons and the projected month](images/statistics.png)

Under the chart, for its range: the **average**, the **minimum** (the lowest average, the load that never switches
off), the **peak** and the **energy**, with its **cost** when you've set a price (**Settings › General › Time and
energy price**). Then the **last 30 days**:
- the energy of each day, the PDU's days in its timezone (Settings › General); today, still going, and days with
  gaps in the data are lighter;
- the **trend**: the straight line through the complete days, as how many watts it rose or fell over the 30 days
  (steady when that's under 2 % of the average);
- the change on the **24 hours** and the **7 days** before, compared by average power, so a gap in the data doesn't
  skew them;
- the **projected month**: a 30-day month at the last 7 days' rate, in kWh and in money;
- the **last 365 days**: the energy and its cost.

**12 months** shows the same per month. The PDU keeps every day's total for a year: one small write to its flash a
day, kept across restarts, left out of backups (it's a measurement, like the history).

An outlet's page has the same for that outlet. The [API](The-REST-API) has them as `GET /stats` and
`GET /outlets/{n}/stats`, and [Home Assistant](Home-Assistant-and-MQTT) gets them as sensors.

## The event log

**Events** lists what happened: switching (and who did it), alarms, sign-ins, setting changes and restarts.

![The event log](images/events.png)
