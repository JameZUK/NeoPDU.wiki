
Installing NeoPDU takes about five minutes, from Raritan's own web interface. Nothing is switched on the way.

> [!IMPORTANT]
> Read [Before you install](Before-you-install) first. Update to Raritan's firmware **1.5.13** before you start:
> the installer is refused on older versions ("Current firmware too old").

## 1. Download the installer

From the [latest release](https://github.com/JameZUK/NeoPDU/releases/latest), download
`neopdu-installer-<version>.bin`.

The installer contains NeoPDU only. It doesn't touch the bootloader or the relay boards' firmware.

## 2. Your settings

There's nothing to do. The installer keeps Raritan's settings on the PDU:
- **the network settings** are used from the first start, so the PDU comes back at the address it had;
- **outlet names, groups, delays and thresholds** stay in Raritan's settings until you
  [import them](Importing-stock-settings) after the first start: one step in the web interface. Until then the
  outlets are called "Outlet 1", "Outlet 2"…

A note of the network settings is still worth having (Raritan's **Device Settings › Network**).

## 3. Upload it

1. Sign in to Raritan's web interface as an administrator.
2. Go to **Maintenance › Update Firmware**.
3. Choose the installer file and click **Upload**.
4. Raritan's page shows the file's details. It calls it version **01.05.13, build 0**: Raritan's updater only takes
   files for its own version. Click **Update**.

The PDU writes NeoPDU to its flash and restarts. **Don't remove its power while it does.**

## 4. Find it on the network

NeoPDU starts with the network settings Raritan's firmware had:
- **A fixed address:** it comes back at the same address, with the same gateway, DNS and time servers. Open
  `https://<that address>/`.
- **DHCP:** it asks for an address again, under the PDU's device name from Raritan's settings (or `pdu` if that
  name can't be a hostname). Your DHCP server usually gives it the same address as before. If not, look in its
  list of clients for that name, or for the MAC address on the PDU's label.

With DHCP and no DHCP server answering, it answers at **`https://169.254.100.100/`**. Plug a laptop straight into
the PDU's Ethernet port: with no DHCP there either, the laptop gives itself an address in the same range
(169.254.x.x), and the page opens. Set the PDU's address in [First start](First-start#3-the-network).

While it starts, the front display shows **0.1** and **pdu**, then the line current (**L1**).

Then go on to [First start](First-start).

## If it doesn't come back

Give it five minutes. Then:
- **The display shows readings but there's no web page:** the network settings are the likely cause. Check your
  DHCP server's leases, and that the PDU's cable is in the **Ethernet** port, not the Serial one. Then try
  `https://169.254.100.100/` with a laptop plugged straight in (above).
- **The display stays blank or frozen:** see [Recovery](Recovery-and-going-back-to-stock).
