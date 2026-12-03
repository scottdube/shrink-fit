# shrink-fit firmware

PlatformIO project for the controller of the BT30 induction shrink-fit machine.
The production build targets a **NodeMCU-32S** (38-pin, classic ESP32).
Requirements and rationale live in
[`../docs/requirements.md`](../docs/requirements.md); every requirement ID in
the source (`CR-01`, `SR-03`, `§6.14`) refers to that document.

## Status (last bench session 2026-09-07)

**Working, measured on the machine:**

- **Rectifier link.** The CAN session with the R48-3000e3 runs end to end:
  handshake, 6 s keep-alive, voltage and current-limit commands, telemetry.
- **Arming.** The controller waits for the bus to read at least 40 V over CAN on
  three consecutive samples and for 30 s to pass, then commands the operating
  point. If that has not happened within 90 s it faults.
- **Timed cycles.** Start and stop come from buttons or the console. The SSR
  closes for a duration picked from a 5 to 30 s ladder.
- **Cycle log.** Every cycle, including an aborted one, prints a JSON line with
  the rectifier's own voltage, current, internal temperature and AC input.
- **Remote access.** OTA updates and a telnet console that mirrors USB serial.

**Written but not in use:**

- **Energy-dosed cycles (`DOSED` mode).** The firmware refuses them until the
  shunt is calibrated (`SHUNT_CALIBRATED` in `config.h`). Where the INA228 sits
  electrically is also undecided: the DC bus floats against logic ground, so
  the part cannot simply go on the controller's ground (requirements §6.16).

**Not built. The firmware says so at boot and does not pretend otherwise:**

| Missing hardware | Flag in the source | What the firmware does meanwhile |
|---|---|---|
| E-stop chain | `ESTOP_FITTED 0` | Treats the E-stop as closed |
| AC contactor | `CONTACTOR_FITTED 0` | Cannot remove mains. Opening the SSR is its only protective action. |
| Coolant flow sensor | `FLOW_INTERLOCK 0` | Flow check always passes |
| Coolant temperature probes | none; the read is a stub | Coolant temperature check is skipped |
| Display, encoder, status lamps | pins assigned only | A blinking status LED, and a button on the encoder's switch pin that steps the cycle duration |

Each flag set to 1 brings its check back. Until then the operator is the
interlock.

**Network posture is bench-only.** The telnet console is unauthenticated and can
start a cycle, and OTA has no password. Do not put this on a network you do not
control.

## Control law

The design is to end each cycle on **accumulated energy**, never on elapsed
time, with time kept only as an absolute abort ceiling. That makes the process
immune to line sag, rectifier foldback and coil resistance drift.

Today every cycle is `TIMED`, because the shunt is not calibrated.

```
BOOT ─▶ ARMING ─▶ IDLE ──start──▶ PRECHECK ─▶ HEATING ──time or dose met──▶ SETTLE
                   ▲                                                          │ 200 ms
                   └────────── COOLDOWN (60 s) ◀────────── MEASURE ◀──────────┘

any failed check ─▶ FAULT (latched, SSR open). `ack` on the console returns to ARMING.
```

## What this firmware is not

1. **Not the E-stop.** The design puts the E-stop in the AC contactor's coil
   circuit, in hardware. `estopClosed()` only reports status.
2. **Not a temperature controller.** A thermocouple inside a kW-class induction
   field cannot be read during the cycle (requirements §8.3), and the on-board
   thermocouple channel was deleted. Peak temperature comes from a handheld
   thermocouple and temper color after the cycle.
3. **Not the output enable.** CAN sets the rectifier's voltage; the **SSR**
   delivers the hard voltage step the ZVS stage needs to start. The rectifier
   slews a new setpoint at about 2.5 V/s, and a slow ramp into the ZVS stage is
   the condition that drives both MOSFETs into conduction.
4. **Not the mains switch.** By design the firmware can only drop mains, never
   energize it, and with no contactor fitted it cannot do even that yet.

## Layout

| Path | Contents |
|---|---|
| `include/config.h` | Pin map, limits, bus setpoint, what-is-fitted flags, preset table |
| `src/main.cpp` | Cycle state machine, arming, interlocks, console, OTA, cycle log |
| `src/r48_can.*` | Rectifier session: handshake, keep-alive, setpoints, telemetry decode |
| `src/energy.*` | INA228 on the shunt: hardware energy accumulation for `DOSED` mode |
| `src/ina228_test.cpp` | Bench tool where the INA228 and the rectifier CAN protocol were first brought up |
| `src/can_loop.cpp` | Two-node CAN bench test and transceiver jigs |
| `src/bringup.cpp` | First-flash diagnostic for the ESP32-S3: flash report, I2C scan, listen-only CAN sniffer |
| `src/testrig.cpp` | The earlier ESP32-S3 timed-cycle rig. **Does not compile at HEAD** (see below). |

Pins are assigned in [`../docs/pinmap.md`](../docs/pinmap.md) first and copied
into `config.h`. The bench wiring departs from it in one place, the start and
stop buttons, and `config.h` explains why.

## Build environments

| Environment | Board | What it is |
|---|---|---|
| `controller` | NodeMCU-32S | **The machine firmware** |
| `controller_ota` | NodeMCU-32S | Same, uploaded over the network |
| `controller_bench` | NodeMCU-32S | Bypasses arming and every interlock for desk testing. Never flash it to a machine that can heat. |
| `ina228_*` | 38-pin ESP32 | INA228 and rectifier CAN bring-up tools |
| `can_loop*`, `can_jig_*` | ESP32 or S3 | CAN transceiver bench tests |
| `bringup` | ESP32-S3 Super Mini | First-flash diagnostic |
| `testrig`, `testrig_ota` | ESP32-S3 Super Mini | Superseded by `controller`. `pio run -e testrig` has failed since the 2026-09-07 merge removed two names it uses from `config.h`. |
| `esp32s3_shrink` | ESP32-S3 | Leftover from the original skeleton. Its source filter excludes every file. |

```
pio run -e controller -t upload
```

OTA needs the computer on the same network segment as the board, because the
board connects back to the computer during the upload. OTA is serviced only in
`IDLE` and `FAULT`, never with the SSR closed.

## Bus voltage

`BUS_SETPOINT_V` is **41.5 V** and should stay there. The ZVS MOSFETs are 200 V
parts (IRFP260N). At 41.5 V the idealized peak drain voltage is about 130 V,
and at 48 V about 151 V. 48 V is a hard ceiling, enforced in `config.h` and
again inside `R48::setVoltage()`. Scope the actual drain voltage (VR-05) before
raising the setpoint at all.

## The rectifier session

The CAN protocol started from
[anikrooz/Emerson-Vertiv-R48](https://github.com/anikrooz/Emerson-Vertiv-R48)
and was then corrected against meters. Requirements §6.14 has the frames. What
the firmware depends on:

- **125 kbps.** The rectifier's port is unterminated, so the controller's
  transceiver carries the termination.
- **Setpoints last only while the session does.** After about 37 s of
  controller silence the rectifier reverts to its defaults. A hung controller
  therefore cannot leave a commanded voltage on the bus for long, and
  `R48::service()` must run from the main loop unconditionally.
- **The current limit is coarse.** It works from about 50 A up. Below that the
  rectifier's constant-current loop hunts into this coil.
- **Info frame `0x01` is not a setpoint readback.** It is the active regulation
  target and it lags. In current limit it reports the sagged bus voltage.

## The preset table is not calibration

Every energy in `PRESETS[]` is a prediction from the requirements analysis and
carries `provisional = true`. The calibration campaign (VR-07, 1/2 in first,
1/8 in last) is meant to replace all six with measured values. `provisional` is
logged with every cycle so the record shows which numbers were measured and
which were predicted.

## The log is the metrology

The cycle log is the machine's bore-wear instrument as well as its diagnostics.
The requirements analysis (§8.2) predicts that release energy tracks remaining
interference closely enough to show holder wear, once cycles are dosed. So
every cycle is logged, including aborts.

The log goes to serial and telnet only. Nothing is stored on the board yet.
