## Going back to Raritan's firmware

> [!WARNING]
> **There's no way back yet.** No tool puts Raritan's firmware back on a PDU that runs NeoPDU. One is planned: it
> will build a system image from Raritan's own firmware file (**PX-1.5.13**, which you download from Raritan) and the
> Raritan settings the installer kept on the PDU. Until it's released, treat installing NeoPDU as one-way.

## When the PDU doesn't start

If the web interface and SSH don't answer after several minutes, the serial console shows what NeoPDU is doing. It
can't yet bring back a PDU whose system doesn't start at all (below).

### The serial cable

The PDU's **Serial** port is an RJ-45, but it is **not wired like a Cisco console port**. A Cisco console cable can
damage your computer's serial port or the PDU: **don't use one.**

Make a cable from:
- a DB9-female-to-RJ-45 modular adapter (the kind with loose pins you push in);
- a straight network patch lead;
- a USB-to-RS-232 adapter (a proper RS-232 one with a DB9 plug, not a 3.3 V "TTL" module).

Wire the adapter like this, and **leave every other pin unconnected**:

| PDU (RJ-45 pin) | Computer (DB9 pin) |
|---|---|
| 4 (data out) | 2 |
| 5 (data in) | 3 |
| 2 (ground) | 5 |

> [!CAUTION]
> RJ-45 pin 3 carries **+5 V**. Make sure it isn't connected to anything.

Settings: **115200 baud, 8 data bits, no parity, 1 stop bit, no flow control**. For example:
`picocom -b 115200 /dev/ttyUSB0`.

### What you'll see

NeoPDU's kernel prints its start-up messages on this port at 115200 baud. Press Enter for a root shell: what you get
then is set in **Settings › SSH and console** ([The serial console](Security-and-sign-in#the-serial-console)). When
NeoPDU fails to start, the console opens whatever the setting, asking for the console password if one is set. From
the shell, `dmesg` shows what went wrong.

What the serial port can't do yet is load a new system into a PDU that doesn't start. That needs the bootloader's
console, and on a PDU as it left the factory, Raritan's bootloader prints nothing and won't take commands. A PDU
left without a working system (a power cut at the wrong moment of the install) then needs its flash chip
reprogrammed.
