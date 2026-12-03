# shrink-fit

A home-built induction heater for shrink-fit tool holders: it heats a **Haas BT30
shrink-fit holder** enough to drop a carbide tool in (or pull one out), for tool
shanks from 1/8 in to 1/2 in. Built for a Tormach 1100MX.

It is built around a 3000 W ZVS induction kit, an Emerson/Vertiv **R48-3000e3**
telecom rectifier on 240 V, and an ESP32 that supervises the rectifier over CAN
and fires the heating cycles.

> **This is a build log, not a kit or a set of instructions.** The machine runs
> a 56 A DC bus from 240 V mains and puts several hundred degrees into steel in
> seconds. The safety chain described in the docs is not finished. Do not copy
> the bench setup as it stands.

## Status (September 2026)

- **It works.** The first carbide tool went into a BT30 holder on 2026-08-31.
  With a 19.5 mm work coil the holder nose reached 250 °C in 10 s, and insertion
  took about 285 °C.
- **The rectifier is under CAN control.** Voltage and current limit are set over
  CAN and its telemetry is logged with every cycle.
- **One ESP32 (NodeMCU-32S) runs the machine on the bench:** it arms against the
  rectifier, commands the operating point, and fires timed cycles from real
  buttons.
- **Not done:** the hardware safety chain (E-stop, contactor, coolant flow
  switch), the enclosure, energy-dosed cycles (waiting on shunt calibration),
  and the controller PCB layout.

[`docs/status.md`](docs/status.md) is the running record and is always more
current than this page.

## What was learned

- **Coil coupling matters more than power.** The kit's stock 60 mm coil barely
  sees a small holder. A 19.5 mm coil gave three times the heating rate on
  two-thirds of the input power.
- **Check every instrument against one that fails differently.** Two meters on
  this bench gave plausible, wrong numbers inside the induction field. A clamp
  meter on the mains side and temper colors on a steel bar caught them.
- **A thermocouple cannot be trusted during the cycle.** The field induces
  voltage in it and heats the junction. Temperature is checked after the cycle;
  the cycle itself ends on time now and on accumulated energy later.
- **The DC bus floats and stays floating.** Bonding it to earth was considered
  and withdrawn, with the reasoning in the docs.
- **The rectifier's CAN protocol,** as measured rather than as found online, is
  written up in [`docs/requirements.md`](docs/requirements.md) §6.14.

## Where things are

| Path | Contents |
|---|---|
| [`docs/exec-summary.md`](docs/exec-summary.md) | The original case for the build (August 2026). Some predictions there were later corrected by measurement. |
| [`docs/status.md`](docs/status.md) | Dated bench log: what is proven, what was withdrawn, what is next |
| [`docs/roadmap.md`](docs/roadmap.md) | Staged build plan, safety stage first |
| [`docs/requirements.md`](docs/requirements.md) | Requirements, analysis and the rectifier CAN notes |
| [`docs/quickstart-1-8.md`](docs/quickstart-1-8.md) | The procedure used for the first 1/8 in tools |
| [`docs/pinmap.md`](docs/pinmap.md) | Controller pin assignments |
| [`docs/design-references.md`](docs/design-references.md) | Other builds studied |
| [`docs/TRAPS.md`](docs/TRAPS.md) | Corrections and surprises, so they are not repeated |
| [`docs/bom.md`](docs/bom.md), [`BOM.md`](BOM.md) | Costs, and the controller bill of materials |
| [`firmware/`](firmware/) | PlatformIO project for the ESP32 controller and the bench test builds |
| [`hardware/shrink-fit-controller/`](hardware/shrink-fit-controller/) | KiCad 10 controller board, designed to be isolation-milled single-sided |
| [`hardware/guard-plate/`](hardware/guard-plate/) | Bottom guard plate drawings |
