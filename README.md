# Missile Command for KriSTer (AMD Kria KV260)

KV260 port of **Missile Command** (`missilecommand`) built on the [`KriSTer-devel`](https://github.com/KriSTer-devel) FPGA framework.

## Verification Status

- **Category:** Arcade
- **Status:** **VERILATOR SIM PASS (pending Vivado .bit.bin + morning KV260 HDMI test)**
- **Live HDMI Output:** Verilator PASS: 771 HS, 2 VS frames, 694 DE lines, AR=4:3 (20.000MHz PLL, 0.000% err)
- **Test Media:** Pending morning KV260 HDMI test *(no ROMs or BIOS files are included in this repository)*
- **PLL:** VCO `850.000 MHz` (err `0.0000%`)

## Upstream Attribution

- **Upstream MiSTer Core:** [https://github.com/MiSTer-devel/Arcade-MissileCommand_MiSTer](https://github.com/MiSTer-devel/Arcade-MissileCommand_MiSTer)
- **Upstream Commit:** `5c0e6d4530d2`

## Repository Layout

- `rtl/` — KV260-ported HDL sources (`pll.sv`, `emu_patched.sv`, `kv260_core_emu_adapter.sv`, and Vivado-patched upstream RTL)
- `kv260/` — Portable Vivado 2024.1 build Tcl (`build_missilecommand_kv260.tcl`), clock-domain constraints (`core_async_clks.xdc`), drop-in core manifest (`missilecommand.kvcore`), and `manifest.json`

## Building & Deploying

1. Clone the shared KriSTer base repositories alongside this core:
   ```bash
   git clone https://github.com/KriSTer-devel/Template_KriSTer.git
   git clone https://github.com/KriSTer-devel/Main_KriSTer.git
   git clone https://github.com/KriSTer-devel/Arcade-MissileCommand_KriSTer.git
   ```
2. Clone the upstream MiSTer core at commit `5c0e6d4530d2`:
   ```bash
   git clone https://github.com/MiSTer-devel/Arcade-MissileCommand_MiSTer.git Arcade-MissileCommand_KriSTer/upstream
   git -C Arcade-MissileCommand_KriSTer/upstream checkout 5c0e6d4530d2
   ```
3. Run Vivado 2024.1 in batch mode:
   ```bash
   export KRISTER_TEMPLATE_DIR="$(pwd)/Template_KriSTer"
   export UPSTREAM_CORE_DIR="$(pwd)/Arcade-MissileCommand_KriSTer/upstream"
   vivado -mode batch -source Arcade-MissileCommand_KriSTer/kv260/build_missilecommand_kv260.tcl
   ```
4. Deploy the generated `.bit.bin` and `kv260/missilecommand.kvcore` using `Main_KriSTer` (`kv260-hps-daemon` / `kv260-menu`), providing your own legally obtained ROMs on `/media/fat/games`.

## License & Media Policy

This repository contains **source code only**. No copyrighted ROMs, BIOSes, bitstreams, or screenshots are distributed here. Upstream RTL retains its original open-source license from `https://github.com/MiSTer-devel/Arcade-MissileCommand_MiSTer`.
