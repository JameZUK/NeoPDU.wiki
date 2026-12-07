NeoPDU can bring your Raritan settings across, so you don't have to set everything up again.

> [!IMPORTANT]
> **The import is a step you take.** After the install, NeoPDU uses Raritan's network settings straight away, but
> nothing else: the outlets are called "Outlet 1", "Outlet 2"… with NeoPDU's default delays until you import.

## What comes across

| Comes across | Doesn't |
|---|---|
| Outlet names | Passwords, users and keys: never read at all |
| Each outlet's power-up state and cycle delay | Network settings: the installer keeps those from the first start |
| The power-on order and delays | SNMP, LDAP, RADIUS settings (NeoPDU has none) |
| Outlet groups | |
| Outlet current thresholds | |
| The controller's temperature limits | |
| External sensors: names, locations, thresholds, contact types | |
| The site's altitude | |

Sensor settings wait until each sensor is plugged in, then apply to it.

## How

**Settings › Import stock settings**:

1. **From this PDU**: the installer kept Raritan's settings in the flash, and NeoPDU reads them from there.
   Or **from files**: Raritan's `!config` and `!system` files, if you saved them.
2. NeoPDU shows what would change. Nothing is changed yet.
3. **Apply.**

Importing doesn't switch any outlet. You can import again later: each import changes only what its preview
lists.
