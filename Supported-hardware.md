NeoPDU runs on the **first-generation Raritan Dominion PX**: the PDUs that ran Raritan's firmware 1.x, up to
1.5.13 (2015). The later PX2 and PX3 families are different hardware, and NeoPDU doesn't run on them.

## Models

| Model | Outlets | Status |
|---|---|---|
| **DPCR8A-16** | 8 switched, each metered, 16 A inlet | **Works.** NeoPDU's development unit, in daily use |
| **DPXR20A-16** | 20 switched, 16 A inlet | **Runs.** Installed with the installer in December 2026: outlet states and metering correct, switching not exercised yet |
| Any other first-generation PX | | Not yet. NeoPDU won't switch outlets on a model it doesn't know |

Why models matter: inside, the outlets are driven by small relay boards on an internal bus. Each model wires its
outlets to those boards differently, and NeoPDU has to know the map before it switches anything. Adding a model is
usually a short table, once someone with that model can test it.

### Have another model?

Open an issue titled "Model: <your model>" with:
- the model and serial label from the PDU (the serial number can be blanked);
- the firmware version (Raritan's web interface shows it);
- the number of outlets, and whether each is metered.

## What's inside

All first-generation PX units share one controller board:

| | |
|---|---|
| Processor | Faraday KIRA100 (FA526 core, ARMv4), about 200 MHz |
| Memory | 32 MB |
| Storage | 8 MB NOR flash: the bootloader (256 KB) and one 7.75 MB filesystem |
| Network | 10/100 Ethernet |
| Relay boards | Cypress PSoC microcontrollers on an internal RS-485 bus: they switch and meter the outlets |
| Front panel | 7-segment display, two buttons, beeper |
| Sensor port | 1-Wire (through a DS2482 bridge), for Raritan's temperature, humidity, air and contact sensors |
| Serial port | RJ-45 on the front, labelled **Serial**: the console (see [Recovery](Recovery-and-going-back-to-stock)) |

NeoPDU uses all of it. The relay boards keep Raritan's own firmware: NeoPDU talks to them, but never rewrites them.

## Firmware on the PDU

Update to Raritan's last firmware, **1.5.13**, before installing NeoPDU. It's still on Raritan's website. The
installer has only been tried from 1.5.13.
