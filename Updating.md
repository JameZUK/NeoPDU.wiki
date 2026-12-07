![The firmware page](images/firmware.png)

New versions of NeoPDU come as an `.npu` file in the [releases](https://github.com/JameZUK/NeoPDU/releases).

## Updating, safely

**Settings › Firmware**:

1. **Upload** the `.npu` file. NeoPDU checks its signature and shows the version and who signed it.
2. **Install.** The new version starts **on trial**, from memory. Nothing is written to the flash yet. The outlets
   aren't touched.
3. **Try it.** You have **10 minutes**.
4. **Keep** it, and it's written to the flash. Or **Undo**. Or do nothing: after 10 minutes, or at a restart, the
   PDU goes back to the version it had.

So an update that doesn't start, or can't reach the network, puts itself right.

**Removing a kept update** (Settings › Firmware) goes back to the version the PDU was installed with.

## Signatures

Updates from this project's releases are signed with the project's key, and every NeoPDU build trusts it.

An update that isn't signed with a key the PDU trusts (someone's own build, for example) still installs, but only
after an admin has read the warning and confirmed.

## What an update covers

An `.npu` update replaces NeoPDU's program and its web interface. The Linux kernel and the rest of the system change
rarely. When they do, the release notes say how to update them.
