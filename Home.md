![NeoPDU: open firmware for Raritan Dominion PX rack PDUs](images/banner.png)

**NeoPDU** is open firmware for first-generation **Raritan Dominion PX** rack PDUs. It replaces Raritan's 2015
firmware with a current Linux kernel, a small Rust program (`pxd`) and a web app that runs in your browser.

![The dashboard](images/dashboard.png)

## Start here

1. **[Supported hardware](Supported-hardware)**: check your model.
2. **[Before you install](Before-you-install)**: what changes, what you lose, what to have ready.
3. **[Installing](Installing)**: put NeoPDU on the PDU.
4. **[First start](First-start)**: create your account, set the network, add a certificate.

## Using it

| | |
|---|---|
| [Outlets and groups](Outlets-and-groups) | Switching, cycling, groups, start-up behaviour, critical outlets, alerts |
| [Sensors and the front panel](Sensors-and-the-front-panel) | 1-Wire sensors, the controller's temperature, the display, the beeper |
| [Home Assistant and MQTT](Home-Assistant-and-MQTT) | Outlets as switches and sensors in Home Assistant |
| [The REST API](The-REST-API) | Tokens, examples, live updates, OpenAPI |
| [Security and sign-in](Security-and-sign-in) | Users, roles, passkeys, certificates, SSH |
| [Backup, syslog and email](Backup-syslog-and-email) | Saving settings, and sending events elsewhere |
| [Importing stock settings](Importing-stock-settings) | Bringing your Raritan configuration across |
| [Updating](Updating) | New versions, tried before they're kept |

## Under the hood

- [How it works](How-it-works): the hardware, the boot, the relay boards, the software.
- [Building from source](Building-from-source): toolchains, and running NeoPDU on your own computer.
- [Recovery and going back to stock](Recovery-and-going-back-to-stock): the serial console, and why there's no way back to Raritan's firmware yet.

Questions? See the [FAQ](FAQ), or ask in
[Discussions](https://github.com/JameZUK/NeoPDU/discussions).
