## Backup

![Backup and restore](images/backup.png)

**Settings › Backup and restore** downloads one file, `neopdu-<hostname>-<date>.json`, with:
- the outlets, groups, sensors, Home Assistant settings and the controller's;
- the network and SSH settings.

**With a passphrase** (8 characters or more), it also holds the accounts, the HTTPS certificate and its key, and
the MQTT and email passwords, encrypted (Argon2id and ChaCha20-Poly1305). Nothing can open that part without the
passphrase, so keep it somewhere safe.

### Restoring

Choose the file, and NeoPDU first shows what it holds and what would change. Then choose what to restore:

| Part | Notes |
|---|---|
| Settings | Takes effect at once |
| SSH | Takes effect at once |
| Network | Tried at the next restart, kept only if you confirm within 10 minutes |
| Accounts, certificate, passwords | Need the passphrase. Restoring accounts signs everyone out |

A backup restores onto a PDU with the same number of outlets: another one of the same model, or the same one after
a reinstall.

## Syslog

**Settings › Syslog and email** sends events to a syslog server, over UDP, TCP, or TCP with TLS. Choose which
kinds of event go (all, by default). **Send test** checks it.

## Email

The same page sends events by email. Choose which kinds: alarms, switching, sign-ins, and so on.

- **The server:** STARTTLS (port 587), TLS (465), or neither for a relay on your own network.
- **Batching:** events that come together go in one email, so a burst of alarms is one message, not twenty.
- **Send test** checks the settings.
