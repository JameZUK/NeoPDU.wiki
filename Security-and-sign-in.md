NeoPDU switches power to your equipment, so it's built to be hard to misuse: modern HTTPS, few ways in, and
accounts that can only do what they need.

## What's running

| Port | What |
|---|---|
| 443 | HTTPS: the web interface and the API (TLS 1.2 and 1.3) |
| 80 | Redirects to HTTPS, nothing else |
| 22 | SSH, if you turn it on (keys only) |

That's all. NeoPDU has no SNMP, IPMI, telnet or FTP. It connects out to your MQTT broker, syslog and mail server if
you set them up.

## Roles

| Role | Can |
|---|---|
| **Admin** | Everything |
| **Operator** | See everything, and switch outlets (all, or the ones listed for them) |
| **Viewer** | See everything, change nothing |

Add users in **Settings › Users**. Signed-in sessions end after 30 minutes without use, and after 12 hours in any
case.

## Two-step sign-in

Each user can add, in **Settings › My account**:
- **an authenticator app** (codes that change every 30 seconds);
- **passkeys** (your phone, a security key, or your computer's fingerprint reader);
- **recovery codes**, for when the others aren't to hand.

With a passkey you can sign in without typing a password at all.

> [!NOTE]
> Passkeys need the PDU to have a DNS name and a certificate your browser trusts (see below). Browsers don't
> offer them for a bare IP address.

**Locked out?** Another admin can turn off your two-step sign-in in Settings › Users. If you're the only admin,
over SSH: `pxd --reset-mfa <username>`.

## Certificates

NeoPDU makes a self-signed certificate at first start. Replace it with one your devices trust in
**Settings › HTTPS certificate**: paste the certificate (with its chain) and the key. The key must be ECDSA P-256 or
P-384, or RSA 2048 to 4096 bits. NeoPDU checks the pair before using it, and switches without a restart.

**Automatic renewal:** make an API token with the **certificate** role. It can install certificates and do nothing
else. In your ACME client's deploy hook (certbot, acme.sh, lego):

```sh
cat privkey.pem fullchain.pem | curl -X PUT --data-binary @- \
     -H "Authorization: Bearer $TOKEN" https://pdu.example/api/v1/settings/tls
```

## SSH

SSH is for repairs and for the curious. You don't need it day to day.

It's off until you set it up. In **Settings › SSH and console**:
- add the public keys that may log in. There are no passwords over SSH;
- turn it on, off, or **on for a while** (it turns itself off again, and at the next restart).

Each PDU makes its own SSH host key the first time SSH starts, and keeps it.

If NeoPDU itself keeps failing to start, SSH comes on by itself with your saved keys, so you can still get in.

## The serial console

The front **Serial** port gives a root shell to whoever has a cable there ([the cable](Recovery-and-going-back-to-stock#the-serial-cable)).
In **Settings › SSH and console**, choose what it does when someone presses Enter:
- **Off** (the setting until you choose one): nothing but the kernel's messages;
- **Password**: a root shell after the console password. It's only for the console, not an account. Three wrong
  passwords in a row wait 30 seconds;
- **Open**: a root shell without a password. Use it on a bench, not in a shared rack.

Whatever the setting, the console is the way back when NeoPDU fails to start (it keeps exiting, or the flash can't
be read). It then asks for the console password if one is set, and opens without one if none is. A password set
stays when you change the setting, so it guards that case too. Each shell opened and each wrong password goes into
the event log.

The setting comes with NeoPDU 0.2.0. Before it, the console always gave a root shell without a password.

## Updates are signed

Every NeoPDU update is signed. The PDU checks the signature before it installs anything, and tells you whose key
signed it. See [Updating](Updating).
