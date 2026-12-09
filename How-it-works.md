The short version: Raritan built a small Linux computer that talks to a few relay boards. NeoPDU replaces the
software on that computer and leaves the rest alone.

![The System page](images/system.png)

## The pieces

```
  your browser ─┐                      ┌── front panel (display, buttons, beeper)
  Home Assistant ┼── Ethernet ── controller board ──┼── 1-Wire sensor port
  scripts ──────┘     (Linux + pxd)     └── RS-485 bus ── relay boards ── outlets
```

| Piece | What it is |
|---|---|
| **The controller** | An ARMv4 processor, 32 MB of memory, 8 MB of flash |
| **U-Boot** | Raritan's bootloader, unchanged. It loads the kernel from the flash |
| **Linux 6.18** | A long-term-support kernel, with seven small patches for this board |
| **pxd** | NeoPDU's program, in Rust: the relay boards, the web server, the API, MQTT, history, users |
| **The web interface** | Svelte and TypeScript, built ahead of time and served by pxd |
| **BusyBox and Dropbear** | The small shell and the SSH server |
| **The relay boards** | Microcontrollers with Raritan's own firmware. They switch and measure each outlet |

## The relay boards

The outlets aren't wired to the controller. Each relay board drives a few outlets and measures their power, and the
controller talks to the boards over an internal RS-485 bus.

Raritan never documented that protocol, so it was worked out from the boards' behaviour and their firmware:
- pxd asks each board for its readings once a second;
- to switch, it writes the relay's new state and reads it back;
- if a board stops answering, its outlets show as unknown, and nothing is guessed.

NeoPDU never rewrites the boards' own firmware.

## Starting up

1. U-Boot loads the kernel from the flash, as it always did.
2. Linux mounts the flash, brings up the network and starts the services.
3. A watchdog starts. If pxd hangs, it's restarted. If that doesn't help, the controller resets.
4. pxd reads the relay boards, takes the outlets as they are (it doesn't switch anything at start), and starts
   serving.

The outlets stay as they were throughout: a restart of the controller never switches an outlet.

## The flash

All 8 MB of NOR flash:

| Part | Size | Holds |
|---|---|---|
| U-Boot | 256 KB | Raritan's bootloader and its settings |
| The filesystem | 7.75 MB | The kernel, NeoPDU, your settings and history, and Raritan's old settings |

NeoPDU writes as little as it can: settings and outlet states when they change, and every 15 minutes the energy
counters and the history, a few hundred bytes at a time. Logs and temporary files stay in memory. History lives in a
ring of fixed size, one slot for every 15 minutes of the last 30 days, each written over in its turn: it takes about
0.6 MB of flash even with 20 outlets, and never more.

### How long the flash lasts

Measured over 18 hours on two PDUs, NeoPDU writes about **57 KB a day with 8 outlets and 73 KB with 20**. The
filesystem (JFFS2) writes into free space and later reclaims old space a 128 KB block at a time, by erasing it. At
these rates that's less than one erase a day for the whole flash.

The chip, an Intel 28F640J3, is rated for at least 100,000 erases per block:
- If every erase hit the same block (JFFS2 never does that) the flash would last about **400 years**.
- JFFS2 spreads the erases over the blocks, which puts it nearer **10,000 years**.

Updates are written only when you keep them: the trial runs from memory. A kept update writes 3-5 MB and frees the
version before, which costs each block about one erase. That's around 100,000 updates.

So the flash won't wear out first. The power supply and the relays age long before it. Raritan's bootloader sits in
a block NeoPDU never erases, as it did under Raritan's firmware.

## Why Rust, on a 2008 processor

The processor is an ARMv4 without Thumb, which Rust doesn't support out of the box. NeoPDU's build adds a target
for it, and a small patch to Rust's runtime library. The payoff: one program, memory-safe, that runs comfortably in
32 MB alongside everything else.
