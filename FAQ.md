### Will installing it switch my outlets off?

No. Installing, updating and restarting never switch an outlet. The relay boards hold the outlets' state on their
own while the controller restarts.

### Does it work on my PX2 or PX3?

No. They're different hardware. NeoPDU is for the first-generation Dominion PX only. See
[Supported hardware](Supported-hardware).

### Can I go back to Raritan's firmware?

Not yet. A tool for it is planned: see [Recovery and going back to stock](Recovery-and-going-back-to-stock). Until
it's out, treat installing NeoPDU as one-way.

### Where's SNMP?

Gone, on purpose. Use the [REST API](The-REST-API) or [MQTT](Home-Assistant-and-MQTT) instead. Most monitoring
systems (Home Assistant, Prometheus via an exporter, Zabbix, Telegraf) read one or the other.

### I don't use Home Assistant. Is MQTT still useful?

Yes. The topics are plain JSON, so Node-RED, Telegraf, openHAB or a short script can use them.

### Will it wear out the flash?

No. NeoPDU writes about 60-75 KB a day, mostly the energy counters and history every 15 minutes. At that rate even
the worst case is centuries. See [How long the flash lasts](How-it-works#how-long-the-flash-lasts).

### How accurate are the readings?

They come from the relay boards, as with Raritan's firmware: the same numbers, read once a second.

### Is my data sent anywhere?

No. NeoPDU doesn't phone home, check for updates online or collect anything. It only connects to the MQTT broker,
syslog server and mail server you set up, and to your time server.

### How do I reset the admin password?

Another admin can set a new one in Settings › Users. So keep a second admin account somewhere safe: NeoPDU has
no other way to reset a forgotten password yet.

A lost authenticator or passkey is easier: another admin can turn off your two-step sign-in, or, over SSH (with a
key you added earlier), `pxd --reset-mfa <username>`.

### Who's behind it?

One person with two old PDUs and a lot of curiosity. NeoPDU isn't affiliated with Raritan or Legrand.

### How can I help?

- Owners of models other than the DPCR8A-16 and DPXR20A-16: [tell us about yours](Supported-hardware#have-another-model).
- Owners of Raritan's sensors: try them and report back.
- Bugs and ideas: [issues](https://github.com/JameZUK/NeoPDU/issues) and
  [discussions](https://github.com/JameZUK/NeoPDU/discussions).
