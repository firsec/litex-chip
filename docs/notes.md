# Background notes

Collected 2026-12-01. Prices and shuttle schedules change; check before relying on them.

## Open PDKs

| PDK | Node | Type | Notes |
|---|---|---|---|
| SkyWater SKY130 | 130 nm | Real, manufacturable | Libraries `sky130_fd_sc_hd/hs/ms/ls/hdll`; most open tapeouts. **Our first target (sky130hd).** |
| GlobalFoundries GF180MCU | 180 nm | Real | 3.3 / 5 / 6 V; KLayout DRC/LVS decks published with GF involvement |
| IHP SG13G2 | 130 nm SiGe BiCMOS | Real | Foundry-maintained KLayout decks; free MPW shuttles; used by Tiny Tapeout |
| ASAP7 | 7 nm FinFET | Predictive, not manufacturable | Academic (ASU + ARM) |
| FreePDK45 / Nangate45 | 45 nm | Predictive | Older contests |

## Open signoff tools

| Check | sky130 | gf180mcu |
|---|---|---|
| DRC | Magic (tech file from `open_pdks`), KLayout decks | KLayout decks from the PDK repo; Magic |
| LVS | Netgen; KLayout LVS | KLayout LVS; Netgen |
| Extraction | Magic, OpenRCX | Same |
| STA | OpenSTA with the PDK Liberty corners | Same |
| Antenna / density | KLayout, Magic | KLayout |

- The open decks are not foundry-certified like a commercial Calibre deck. The shuttle operator
  and foundry run their own final checks.
- Timing signoff (OpenSTA + OpenRCX) is accepted by the community, with no SI or certified OCV.
- Efabless (Caravel / chipIgnite) shut down in 2025. ChipFoundry continues chipIgnite on sky130;
  Tiny Tapeout continues on sky130 and IHP.

## Cost (sky130, checked 2026-12-01; verify on the official pages)

| Option | Price | Includes | Notes |
|---|---|---|---|
| ChipFoundry chipIgnite (sky130, Caravel) | ~$14,950 per project | ~100 QFN-packaged parts + evaluation board | ~10 mm² user area; ~5 months turnaround; listed tapeouts 2026-12-07, 2027-05-19, 2027-09-22 |
| Tiny Tapeout (sky130) | ~€70 per tile (digital); analog pins extra | A place on the shared chip | Chip, board (PCB) and shipping extra; price changes per shuttle |
| Tiny Tapeout (IHP) | Not confirmed | — | Earlier IHP runs: chips on loan, shipped only within the EU and Switzerland |

Sources: [ChipFoundry](https://chipfoundry.io/),
[Tiny Tapeout analog specs](https://tinytapeout.com/specs/analog/),
[eeNews: Tiny Tapeout after Efabless](https://www.eenewseurope.com/en/tiny-tapeout-sees-industrial-boost-as-it-recovers-from-efabless-closure/),
[Hackster: Tiny Tapeout IHP terms](https://www.hackster.io/news/tiny-tapeout-opens-an-ihp-shuttle-for-your-open-source-chip-designs-but-beware-the-new-terms-77e0b292cae4).

## Cores

| Core | ISA | Notes |
|---|---|---|
| SERV | RV32I bit-serial | Smallest; many Tiny Tapeout chips |
| PicoRV32 | RV32IMC | Small; early Caravel management core; PicoSoC |
| VexRiscv | RV32, configurable | LiteX default; later Caravel management core |
| Ibex | RV32IMC | OpenTitan; standard ORFS design |
| Hazard3 | RV32IMAC | Used in the Raspberry Pi RP2350 |
| CV32E40P | RV32IMC(F) | OpenHW, heavily verified |
| Microwatt | OpenPOWER 64-bit | Taped out on sky130 |

Plan: VexRiscv or PicoRV32 inside a LiteX SoC. Ibex-class cores run C, FreeRTOS or Zephyr, at
~50–100 MHz on sky130 (Cortex-M0/M3 class). They don't run Linux.

## Demo peripherals

- LED chaser: GPIO + timer.
- Screen: SSD1306 (I²C) or ST7789 (SPI) OLED/LCD; or VGA timing logic.
- **Bluetooth: an external module over UART** (HC-05, or ESP32 / nRF52 as a BLE bridge). The
  2.4 GHz radio is RF/analog and not feasible in the open digital flow.

## LiteX

[enjoy-digital/litex](https://github.com/enjoy-digital/litex), BSD-2-Clause. A Python SoC builder
on Migen: CPUs (VexRiscv, PicoRV32, SERV, Ibex, CV32E40P, Rocket, Microwatt, …), peripherals
(UART, GPIO, SPI, I²C, LiteDRAM, LiteEth, LitePCIe, video), board targets in
[litex-boards](https://github.com/litex-hub/litex-boards). For ASIC use: replace block RAM and
PLLs with ASIC parts.

## Licensing

| Component | License | Effect |
|---|---|---|
| sky130, gf180mcu, IHP PDKs | Apache-2.0 | Free to use commercially |
| OpenROAD (OpenDB, DPL, GRT, …) | BSD-3 | Permissive |
| OpenSTA | GPL-3.0 | Copyleft: applies to software that links it when that software is distributed |
| LiteX | BSD-2-Clause | Permissive |

- GPL-3.0 obligations apply only when software is **distributed** (conveyed): a copy given or
  sold to another party. Internal use, a hosted service, and the chips/GDSII a tool produces are
  not affected.
- A closed commercial tool that links OpenSTA would need: an own timer (or a permissive base such
  as OpenTimer, MIT), a commercial OpenSTA license, a service model, or open-core with separate
  programs. Needs a lawyer's review before any release.
