![The firmware page](images/firmware.png)

New versions of NeoPDU come as `.npu` files in the [releases](https://github.com/JameZUK/NeoPDU/releases), of two
kinds:

- a **system update**, `neopdu-<version>-system.npu`: the Linux kernel, NeoPDU's program and its web
  interface;
- a **program update**, `neopdu-<version>.npu`: the program and the web interface only.

Use the system update. A PDU on NeoPDU 0.1.x takes program updates only: see [Updating from 0.1.x](#updating-from-01x).

## Updating, safely

**Settings › Firmware**:

1. **Upload** the `.npu` file. NeoPDU checks it: its signature, every file, and a system update's kernel image as
   the PDU's boot loader will check it. It shows the version and who signed it.
2. **Install.** The new version starts **on trial**, from memory. Nothing is written to the flash yet. The outlets
   aren't touched. A program update restarts only the program (about 15 seconds). A system update restarts the PDU
   into its new kernel without a reset (about a minute).
3. **Try it.** You have **10 minutes**.
4. **Keep** it, and it's written to the flash. Or **Undo**. Or do nothing: after 10 minutes, or at a restart, the
   PDU goes back to the version it had.

So an update that doesn't start, or can't reach the network, puts itself right. If a system update's kernel
doesn't start at all, the watchdog restarts the PDU into the version it had.

**Keeping a system update** writes the program, then the kernel (under a minute). The new kernel is written
beside the old one, and read back from the flash before it takes the old one's place. A power cut at any point
leaves a kernel that starts: the old one, running the new program, or the new one.

**Removing a kept update** (Settings › Firmware) goes back to the system's own version: the one the PDU was
installed with, or the last system update kept.

## Signatures

Updates from this project's releases are signed with the project's key, and every NeoPDU build trusts it.

An update that isn't signed with a key the PDU trusts (someone's own build, for example) still installs, but only
after an admin has read the warning and confirmed.

## Updating from 0.1.x

NeoPDU 0.1.x doesn't take system updates: it refuses them as "made for a newer NeoPDU". Two steps:

1. Install and keep the release's **program update** (`neopdu-<version>.npu`). The PDU now runs the new
   program on its 0.1.x kernel.
2. Restart the PDU: **About › Restart…** (about 40 seconds; the outlets keep their state). Until then the new
   program still runs from memory, and the system update won't have the memory it needs to start.
3. Install and keep its **system update** (`neopdu-<version>-system.npu`).
