Four things to do the first time you open NeoPDU: create your account, bring your Raritan settings across, check
the network, and give it a proper certificate. Ten minutes at most.

## 1. Create the first administrator

Open `https://<the PDU's address>/`.

Your browser will warn about the certificate. That's expected: NeoPDU made its own (self-signed) certificate when it
first started, and no browser knows it yet. Continue to the page. Step 3 gets rid of the warning.

<img src="images/welcome.png" alt="The welcome page: create the first administrator" width="380">

Choose a username and a password of at least 8 characters. You're signed in straight away.

> [!WARNING]
> Until this account exists, anyone on your network who opens the page first can create it. Do this step as soon
> as the PDU is up.

## 2. Your Raritan settings

NeoPDU doesn't take over your outlet names, delays and groups by itself: until you import them, the outlets are
called **Outlet 1**, **Outlet 2** and so on, with NeoPDU's default delays. The installer kept Raritan's settings on
the PDU, so this takes a minute:

1. **Settings › Import stock settings › From this PDU.**
2. Check the preview: it lists every change.
3. **Apply.** Nothing is switched.

Network settings are the exception: they came across by themselves at the first start. See
[Importing stock settings](Importing-stock-settings) for what comes across and what doesn't.

## 3. The network

**Settings › Network** shows what the PDU is using now: DHCP or a fixed address, the hostname, the DNS servers and
the time server.

To change them, enter the new settings and save. NeoPDU doesn't apply them straight away, because a wrong address
would lock you out:
1. They're tried at the next restart. Restart from the System page when you're ready.
2. Open the PDU at its **new** address and click **Keep**.
3. If you don't keep them within **10 minutes**, or the PDU restarts before you do, it goes back to the old
   settings and tells you so.

## 4. A certificate

The web interface, the API and passkeys all work better with a certificate your devices trust.

**Settings › HTTPS certificate** takes a certificate and its key (PEM, RSA or ECDSA). Get one from your own certificate
authority, or from Let's Encrypt with a DNS challenge. Paste them in, and NeoPDU checks the pair and switches to it
without a restart.

![The certificate page](images/certificate.png)

The previous certificate is kept, so you can go back with one click. For automatic renewal, see
[Security and sign-in](Security-and-sign-in#certificates).

## What next

- Name your outlets and set them up: [Outlets and groups](Outlets-and-groups).
- Add two-step sign-in: [Security and sign-in](Security-and-sign-in).
- Connect Home Assistant: [Home Assistant and MQTT](Home-Assistant-and-MQTT).
