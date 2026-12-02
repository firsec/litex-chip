# litex-chip

A small RISC-V SoC built with [LiteX](https://github.com/enjoy-digital/litex), used as a **real
design to validate our own physical-design tools** while they develop, with **OpenROAD as the
golden reference**, and taken to a **tapeout built entirely with our own tools** if everything goes
well. A long-running project; started 2026-12-01.

## Goals

1. **SoC:** a LiteX SoC (VexRiscv or PicoRV32 + GPIO, UART, SPI, I²C, timer, RAM) that runs C
   programs: LED chaser, text and graphics on an SPI/I²C OLED, and Bluetooth through an external
   UART module.
2. **Golden flow:** the SoC through OpenROAD-flow-scripts (ORFS) on **sky130hd**, from RTL to GDSII.
   This gives the reference metrics and the reference signoff.
3. **Our tools in the loop:** our optimizer at every stage (pre-/post-placement, pre-/post-CTS),
   then our own timer, placer and router, each compared with ORFS and checked by OpenROAD/OpenSTA
   signoff timing, equivalence checks, DRC and LVS.
4. **Tapeout:** the test chip implemented with our own tools. Tiny Tapeout first (small and
   cheap, learn the whole flow), then an MPW slot for the full SoC.

## Why our own tools

Our gate-sizing and buffering optimizer already reaches **much better setup timing (TNS) than
OpenROAD's repair flow** on the industrial-scale designs we've tested, at the cost of some extra
leakage that we're working to recover. This project will show that on real silicon.

We're building a **state-of-the-art physical optimization engine** for every stage of the flow:

| Stage | What it does |
|---|---|
| Pre-placement | Timing-driven sizing, buffering and logic resynthesis on the synthesized netlist |
| Post-placement, pre-CTS | Sizing, buffering and resynthesis with placement-aware parasitics; legalization-aware moves |
| Post-CTS | Setup and hold optimization with the real clock tree; leakage and power recovery |

Next, we'll build **our own static timing engine**: faster incremental timing for optimization,
and a permissive license, so the full tool can be used and shipped without GPL constraints.

To make the flow complete, we'll also build a **state-of-the-art placer and router**, so that the
whole RTL-to-GDSII implementation runs on our own engines.

**The test chip will be implemented entirely with our own tools.** OpenROAD/OpenSTA stays our
**golden reference**: every result we produce must pass its checks (timing, equivalence,
placement legality, DRC/LVS).

## Decisions

| Topic | Decision | Date |
|---|---|---|
| First PDK | **sky130hd** (most tapeouts, ORFS designs, Magic/KLayout DRC, Netgen LVS); IHP SG13G2 and gf180mcu as alternatives | 2026-12-01 |
| SoC builder | LiteX (BSD-2-Clause) | 2026-12-01 |
| Implementation | Our own tools for the test chip: optimizer (pre-/post-placement, pre-/post-CTS), timer, placer, router | 2026-12-01 |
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
| 5 | Our optimizer in the flow | Pre-/post-placement and pre-/post-CTS optimization; results vs `repair_design` / `repair_timing`, all golden checks passing |
| 5b | Our own full flow | Own timer, placer and router; the SoC to GDSII on our engines, checked against ORFS |
| 6 | Signoff | DRC, LVS, antenna, density, multi-corner STA, equivalence |
| 7 | Tapeout + bring-up | Test chip built with our own flow: Tiny Tapeout tile, then an MPW; board and lab tests |

## Layout

| Path | Content |
|---|---|
| `docs/plan.md` | Phase plan with steps and exit criteria |
| `docs/notes.md` | Background: open PDKs, signoff tools, cores, licensing, Bluetooth |
| `soc/` | LiteX SoC description, firmware (C demos) |
| `flow/` | ORFS design config for sky130hd, golden-flow scripts and results |
| `tools/` | Glue: running our tools in the flow, comparisons, golden checks |
