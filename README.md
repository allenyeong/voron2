# Working config backup: voron2 (Pi 5, 64-bit), 2026-12-13

State when backed up: new USB toolhead fully working (EBB36 Gen2 + Orbiter 2 + BTT Eddy USB),
QGL and heated scan bed mesh verified. Taken straight from the Pi (192.168.70.190).

## Contents
| Path | What |
|---|---|
| `printer_data_config/` | `~/printer_data/config` (printer.cfg incl. the SAVE_CONFIG block with the Eddy calibration, mcu.cfg, overrides.cfg, variables.cfg, moonraker.conf, adaptive_bed_mesh.cfg, save_variables.cfg). The symlinks `config`, `macros`, `moonraker`, `scripts` point at `/home/allen/klippain_config` on the Pi and are dangling here; the real files are in `klippain_config/`. `overrides.cfg.pre-eddy` is the file from before the `mesh_min` change. |
| `klippain_config/` | Full Klippain repo incl. `.git` (HEAD 1d9a2b5 plus local changes) |
| `klippain_local-changes.patch` | `git diff HEAD` of tracked local changes against 1d9a2b5. New files (untracked) are only in `klippain_config/`. |
| `firmware/` | `.config` and built binaries for EBB36 Gen2 (USB, with and without Katapult), Eddy USB (stock Klipper LDC1612) and the Katapult build |
| `system/versions-and-units.txt` | git revisions (klipper 716ec7c, moonraker 73e8d79, klippain 1d9a2b5), klipper/moonraker systemd units |

## Hardware / config summary
- MCUs (USB, by-id): Octopus `usb-Klipper_stm32f446xx_360023001950534841313020-if00`,
  EBB36 Gen2 `usb-Klipper_stm32g0b1xx_55001F000C50315058393320-if00`,
  Eddy `usb-Klipper_rp2040_50443403105E5D1C-if00`.
- Extruder: Orbiter 2.0 (`rotation_distance 4.637`, not yet calibrated), hotend thermistor ATC Semitec 104NT-4-R025H42G,
  PID 21.957 / 3.050 / 39.522 (PID_CALIBRATE at 220 C on this board).
- Fans: two part fans on FAN0+FAN1 via `[multi_pin part_fans]` (defined in printer.cfg before the Klippain fan include),
  hotend fan 2-wire on FAN2 (`PD2`).
- Accelerometer: LIS2DW on the EBB36, `axes_map: x,-z,y`.
- Probe switch (printer.cfg, enable only ONE): `eddy_virtual.cfg` (active) or `voron_tap_ebb36gen2.cfg` (fallback).
  - Tap signal is on the Gen2 SERVOS pin PB5 (`PROBE_INPUT`), `^!`, header jumper 5V, `z_offset -0.850`.
  - Eddy: `y_offset 43.7`, `x_offset 0`, `descend_z 0.5`, `reg_drive_current 15`; calibration is in the SAVE_CONFIG block.
    Calibrated cold. Paper test after homing differs by ~0.05 mm; tune on a real first layer.
- Bed mesh: `mesh_min 24,45` (Y>=44 required so the nozzle stays in range with the Eddy Y offset); QGL points are nozzle positions.
- Klipper env: numpy installed in `~/klippy-env`.

## Not in this backup
Wi-Fi secrets, Moonraker database (not portable 32->64 bit, and live LMDB), gcodes, K-ShakeTune_results, the Pi OS itself.

## Restore (same Pi, fresh Klipper/Moonraker/Klippain install)
1. `rsync -a klippain_config/ pi:~/klippain_config/`
2. `rsync -a --exclude '/config' --exclude '/macros' --exclude '/moonraker' --exclude '/scripts' printer_data_config/ pi:~/printer_data/config/`
   and recreate the four symlinks to `~/klippain_config/{config,macros,moonraker,scripts}`.
3. Re-link `gcode_shell_command.py` and `led_effect.py` into `~/klipper/klippy/extras/`, `~/klippy-env/bin/pip install numpy`.
4. Restart klipper. After a restart QGL is cleared and Z must be rehomed.

## Known loose ends
- `.eddy_virtual.cfg.swp` (a vim swap file) exists next to eddy_virtual.cfg on the Pi; harmless, remove when no editor has it open.
- Old CAN setup (can0, gs_usb adapter) is still installed on the Pi; not needed with USB.
- Still to do: rotation_distance check, pressure advance, input shaper, first-layer test.
