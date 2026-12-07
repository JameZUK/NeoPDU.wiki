NeoPDU **replaces** Raritan's firmware. Five minutes here can save an evening later.

## What stays the same

- **Your outlets.** Installing doesn't switch anything: what's on stays on.
- **The hardware's features.** Switching, cycling, per-outlet metering, sensors, the display, the buttons and the
  beeper all work.
- **Your settings, if you want them.** Outlet names, groups, delays, thresholds and sensors can be
  [imported](Importing-stock-settings) after you install. Passwords are never imported.

## What you lose

- **Raritan's web interface and command line (CLP).**
- **SNMP, IPMI and telnet.** Use the [REST API](The-REST-API) or [MQTT](Home-Assistant-and-MQTT) instead.
- **LDAP and RADIUS sign-in.** NeoPDU has its own users and roles.
- **Linking several PDUs together** (Raritan's "shepherd" mode). Home Assistant does that job well.
- **Raritan's support.** The product is end-of-life anyway.

If you depend on SNMP polling from a monitoring system, check it can use the API or MQTT before you start.

## What to have ready

- **A way to reach the PDU's web interface** with an admin login, on firmware 1.5.13 (update to it first: the
  installer is refused on older versions).
- **A note of the PDU's network settings.** NeoPDU keeps them, so the PDU comes back at the same address, but a
  note costs nothing.
- **The parts for a serial cable, if you like to be prepared.** It shows what the PDU is doing if it ever doesn't
  answer on the network: see [Recovery](Recovery-and-going-back-to-stock#the-serial-cable).
- **A quiet moment.** The web interface is away for a few minutes while NeoPDU installs. The outlets aren't
  switched, but don't install while you need to switch something.

## The risks, plainly

- **There's no way back to Raritan's firmware yet.** A tool for it is planned; until then, installing is one-way.
  See [Recovery](Recovery-and-going-back-to-stock).
- **A power cut during the install** (about two minutes, while the PDU writes its flash) can leave it without a
  working system. Recovering from that needs the flash chip reprogrammed: install when the power is steady.
- **NeoPDU is young.** It has run on two units since December 2026. Read [Supported hardware](Supported-hardware)
  first.
- **The PDU powers your equipment.** NeoPDU is careful about switching (it reads every relay back after setting it),
  but treat any new firmware on a PDU with the same caution as a change to the equipment it powers.

## Ready?

On to [Installing](Installing).
