## Try it on your own computer first

NeoPDU runs on a normal Linux or macOS computer against **simulated relay boards**, with 30 days of made-up history.
It's the quickest way to look around, and how the web interface is developed.

You need [Rust](https://rustup.rs) and [Node.js](https://nodejs.org) (a current LTS release).

```sh
git clone https://github.com/JameZUK/NeoPDU
cd NeoPDU
(cd web && npm ci && npm run build)
cd rust && cargo run -p pxd -- --sim --no-tls --data /tmp/neopdu-sim --www ../web/dist
```

Open http://127.0.0.1:8080 and create a user. Switch the simulated outlets as much as you like.

For the web interface with live reload, run `npm run dev` in `web/` alongside it: it passes API calls to the
simulator on port 8080.

## Building for the PDU

The PDU's processor is an ARMv4 (FA526) without Thumb, and its system is EABI Linux with uClibc-ng. One script builds
everything, from nothing:

```sh
./build.sh
```

The first run takes about an hour (most of it is GCC) and about 6 GB of disk. After that, a run rebuilds only what
changed. You can also run single steps: `./build.sh pxd web kernel`.

| Step | What it does |
|---|---|
| `buildroot` | Downloads Buildroot 2021.11 and builds the C cross-toolchain (GCC 10.3, uClibc-ng), BusyBox and Dropbear, with the settings in `hw/buildroot/`. Dropbear is 2026.94, newer than Buildroot's own (`hw/buildroot/tree-patches/`), and uClibc-ng has random DNS query IDs (`hw/buildroot/patches/`). When those patches change, it rebuilds uClibc-ng, BusyBox and Dropbear |
| `mtd` | Builds `mkfs.jffs2` for your computer (the PDU's flash filesystem) |
| `linux` | Downloads Linux 6.18.67 |
| `rust` | Makes a Rust toolchain for ARMv4: a copy of a pinned nightly with `rust/patches/` applied, added to rustup as `px-armv4`. Rust has no ARMv4 target, so `rust/targets/` adds one |
| `pxd`, `web` | NeoPDU's program and its web interface |
| `kernel` | The kernel (with the patches in `hw/kernel/patches/`) and its start-up system, then the PDU's `/uImage` |
| `installer` | The installer for Raritan's Update Firmware page (`tools/lara_build.py installer`): the kernel image and `system/` |
| `update` | The update files for Settings › Firmware: a system update (the kernel too) and a program update |

Every download is checked against a pinned SHA-256 (Buildroot's own downloads by Buildroot's hashes). Everything that
isn't source goes to `../px-build`, beside the repository; set `PX_BUILD` to put it elsewhere.

**You need** Linux, and (Debian and Ubuntu names) `build-essential bc bison flex cpio rsync unzip wget curl file perl
python3 git zlib1g-dev uuid-dev`, plus [rustup](https://rustup.rs) and [Node.js](https://nodejs.org) 20 or later.

**The results** are in `build/`:
- `neopdu-<version>-<commit>.uImage`: the kernel image;
- `system/`: NeoPDU's program and web interface, as the PDU has them;
- `neopdu-installer-<version>-<commit>.bin`: the installer, for Raritan's Update Firmware page;
- `updates/neopdu-<version>-<commit>-system.npu`: a system update (the kernel, the program and the web interface);
- `updates/neopdu-<version>-<commit>.npu`: a program update (the program and the web interface).

An installer built with `local.env` carries your SSH key and built-in network settings; one for anyone else's PDU
is built with `PX_LOCAL_ENV= ./build.sh kernel installer` (no keys: SSH stays off until it's set up in the web
interface).

**Your own settings** go in `local.env` at the top of the repository (it isn't committed):

```sh
PX_SSH_KEY=$HOME/.ssh/id_ed25519.pub # built in: SSH on, with this key, until it's set up in the web interface
PX_NETWORK_CONF=$HOME/pdu-network.conf # built-in network settings, in the format of hw/install/network.conf
PX_SIGNING_KEY=$HOME/.config/neopdu/update.key # sign updates with your own key (below)
```

## Your own update key

Updates are signed. Builds trust the project's key, in `rust/pxd/update-keys.pub`, and a PDU asks an admin to confirm
an update signed by any other key. To sign your own:

```sh
cd rust && cargo run -p pxd -- --update-keygen ~/.config/neopdu/update.key
```

Add the public half (it prints it) to `update-keys.pub` before building, and set `PX_SIGNING_KEY` in `local.env`.
Keep the private half off the PDU and out of the repository.

## Checks

```sh
cd rust && cargo test && cargo clippy --all-targets -- -D warnings && cargo fmt --check
cd web && npm run check
```

Also cross-build pxd for the PDU after any change: the ARMv4 has no 64-bit atomic operations, which a build for your
computer won't notice.

## How the code is laid out

| Folder | What |
|---|---|
| `rust/pxd` | NeoPDU's program |
| `rust/px-relay` | The relay boards' protocol and each model's outlet map |
| `rust/px-panel` | The front panel's display and buttons |
| `rust/px-watchdog` | The watchdog feeder |
| `web/` | The web interface |
| `hw/kernel` | The kernel's configuration and patches |
| `hw/buildroot` | Buildroot's settings for the C toolchain, BusyBox and Dropbear |
| `hw/install` | The installed system's start-up scripts |
| `tools/` | Image builders and checks |
