# litex-chip

A small RISC-V SoC built with [LiteX](https://github.com/enjoy-digital/litex), used as a **real
design to validate our own gate-sizing and buffering optimizer** while it develops, with
**OpenROAD as the golden reference**, and taken to a **tapeout** if everything goes well. A
long-running project; started 2026-12-01.

## Goals

1. **SoC:** a LiteX SoC (VexRiscv or PicoRV32 + GPIO, UART, SPI, I²C, timer, RAM) that runs C
   programs: LED chaser, text and graphics on an SPI/I²C OLED, and Bluetooth through an external
   UART module.
2. **Golden flow:** the SoC through OpenROAD-flow-scripts (ORFS) on **sky130hd**, from RTL to GDSII.
   This gives the reference metrics and the reference signoff.
3. **Our tool in the loop:** our optimizer as an ECO step (after CTS and global route, before
   detailed route), compared with ORFS's own `repair_timing` / `repair_design`, and checked by
   OpenROAD/OpenSTA signoff timing, equivalence checks, DRC and LVS.
4. **Tapeout:** Tiny Tapeout first (small and cheap, learn the whole flow), then an MPW slot for
   the full SoC.

## Decisions

| Topic | Decision | Date |
|---|---|---|
| First PDK | **sky130hd** (most tapeouts, ORFS designs, Magic/KLayout DRC, Netgen LVS); IHP SG13G2 and gf180mcu as alternatives | 2026-12-01 |
| SoC builder | LiteX (BSD-2-Clause) | 2026-12-01 |
| Golden reference | OpenROAD / ORFS + OpenSTA | 2026-12-01 |
| Porting | The optimizer becomes platform-independent without changing its results on its current platform | 2026-12-01 |

## Phases

See [docs/plan.md](docs/plan.md) for the steps, deliverables and exit criteria of each phase.

| # | Phase | Output |
|---|---|---|
| 0 | Environment | LiteX, Yosys, Verilator, ORFS (sky130hd) installed; nothing on the root disk |
| 1 | SoC RTL + simulation | LiteX SoC, C demos running in `litex_sim` / Verilator |
| 2 | FPGA prototype (optional, recommended) | LED chaser, OLED, UART Bluetooth on a cheap FPGA board |
| 3 | Golden ORFS flow | SoC → GDSII on sky130hd, baseline timing, power and area, clean DRC/LVS |
| 4 | Make our tool platform-independent | Per-platform config; results on the current platform unchanged |
| 5 | Our tool as an ECO step | Results vs `repair_timing`, all golden checks passing |
| 6 | Signoff | DRC, LVS, antenna, density, multi-corner STA, equivalence |
| 7 | Tapeout + bring-up | Tiny Tapeout tile, then an MPW; board and lab tests |

## Layout

| Path | Content |
|---|---|
| `docs/plan.md` | Phase plan with steps and exit criteria |
| `docs/notes.md` | Background: open PDKs, signoff tools, cores, licensing, Bluetooth |
| `soc/` | LiteX SoC description, firmware (C demos) |
| `flow/` | ORFS design config for sky130hd, golden-flow scripts and results |
| `tools/` | Glue: running our optimizer as an ECO step, comparisons, checks |
