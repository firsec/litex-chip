# Plan

Each phase has steps, deliverables and an exit criterion.

## Phase 0: Environment

- Install LiteX (+ `litex-boards`), the RISC-V GCC toolchain, Yosys, Verilator, Icarus.
- OpenROAD-flow-scripts (ORFS) with the sky130hd platform; Magic, KLayout, Netgen (via
  `open_pdks` / volare for the PDK build).
- Large data and Docker images stay off the root disk (Docker data-root on a data
  disk).
- **Exit:** ORFS's own sky130hd example (e.g. `gcd`, then `ibex`) runs to GDSII on this machine.

## Phase 1: SoC RTL + simulation

- LiteX SoC: VexRiscv (or PicoRV32) + GPIO, UART, SPI, I²C, timer, SRAM; SPI flash or ROM
  for the program.
- Firmware in C: LED chaser; text and graphics on an SSD1306 (I²C) / ST7789 (SPI) OLED;
  UART echo (later: a Bluetooth module bridge such as HC-05 or an ESP32/nRF52).
- Simulate with `litex_sim` / Verilator; regression tests per demo.
- **Exit:** every demo passes in simulation from a clean checkout.

## Phase 2: FPGA prototype (optional, recommended)

- Same SoC on a cheap FPGA board (iCEBreaker, ULX3S, Arty or Tang Nano) with LEDs, an OLED and a
  UART Bluetooth module.
- **Exit:** the demos run on hardware; a phone talks to the board over Bluetooth.

## Phase 3: Golden ORFS flow (sky130hd)

- Replace FPGA-only parts: block RAM → OpenRAM macros or flop RAM, PLL → an external clock.
- ORFS config in `flow/`: synthesis → floorplan → place → CTS → global route → detailed route →
  GDSII.
- Record the reference metrics per stage: WNS/TNS per corner, slew/cap violations, power
  (leakage, dynamic), area, utilization, runtime.
- Golden signoff on the result: OpenRCX + OpenSTA (tt/ff/ss corners), Magic/KLayout DRC,
  Netgen LVS, antenna.
- **Exit:** DRC/LVS clean GDSII; reference metrics recorded.

## Phase 4: Make our optimizer platform-independent

The optimizer was developed on one predictive PDK. Everything platform-specific moves into a
per-platform config:

- technology and cell LEFs, Liberty libraries per corner;
- Liberty units (time, capacitance, leakage power) instead of fixed ones;
- resize groups built from Liberty (same function and pins) instead of a fixed list, plus a
  per-platform list of cells not to use;
- the buffer and inverter choice from Liberty functions;
- the Vt-flavour naming rule;
- power-grid / placement checks verified on the new platform's grid.

- **Exit:** results on the original platform unchanged, and the tool loads and times the
  sky130hd SoC.

## Phase 5: Our tool as an ECO step

- Insert our optimizer after CTS and global route, before detailed route.
- Compare with ORFS's `repair_design` / `repair_timing` on the same database: WNS/TNS, power,
  area, displacement, runtime.
- Golden checks on every result:
  - timing: OpenRCX + OpenSTA after detailed route, all corners;
  - logic: equivalence check of the netlist before and after (e.g. Yosys `eqy`);
  - physical: `check_placement`, DRC, LVS.
- **Exit:** our results pass every golden check, and are at least as good as `repair_timing`.

## Phase 6: Signoff

- Full DRC (Magic + KLayout decks), LVS (Netgen), antenna, density/fill.
- Multi-corner STA with signoff extraction; IR drop review.
- Full-chip simulation of the final netlist (gate level, with SDF if available).
- The shuttle's own precheck.
- **Exit:** all clean, precheck passed.

## Phase 7: Tapeout + bring-up

- First Tiny Tapeout (small tile, low cost): learn the submission and bring-up flow with a
  small design (SERV/FemtoRV-sized core, LED chaser, UART).
- Then the full SoC on an MPW (e.g. ChipFoundry chipIgnite, sky130).
- Board: chip, LEDs, OLED connector, Bluetooth module header, SPI flash, clock, power.
- Bring-up: first life (LED, UART "hello"), max frequency, power, and comparison with the
  flow's predictions.
- **Exit:** working silicon; measured vs predicted timing and power recorded.
