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

NeoPDU writes as little as it can: settings when they change, and history every 15 minutes, a few hundred bytes at
a time. That's about 0.1 MB a day, so the flash lasts. History lives in a ring of fixed size, one slot for every
15 minutes of the last 30 days, each written over in its turn: it takes about 0.6 MB of flash even with 20 outlets,
and never more.

## Why Rust, on a 2008 processor

The processor is an ARMv4 without Thumb, which Rust doesn't support out of the box. NeoPDU's build adds a target
for it, and a small patch to Rust's runtime library. The payoff: one program, memory-safe, that runs comfortably in
32 MB alongside everything else.
