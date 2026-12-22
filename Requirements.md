# Requirements

Everything on this page has been agreed. The simulated servo has its own page: [Virtual Servo](Virtual-Servo).

## Library (LIB)

| ID | Requirement | When |
|---|---|---|
| LIB-01 | The servo code is a CMake library that other Pico projects can add as a git submodule or with FetchContent | Shaped from M1, packaged by M7 |
| LIB-02 | The servo unit is the main abstraction: one gear motor, one TB6612FNG channel and one AS5600, set up by one config struct | M1 onwards |
| LIB-03 | No global state. Every servo unit is an instance | M1 onwards |
| LIB-04 | The library is layered: a core, with optional protocol and settings layers | M4 onwards |
| LIB-05 | A separate object represents the TB6612FNG chip and owns its standby pin, because one chip serves two servo units. The application turns standby off once the units are ready, and it is the way to switch every motor off at once. A servo unit never uses standby to stop itself: it stops through its own `IN1`/`IN2` pins, so one unit stopping does not affect another. The standby pin is optional, for boards where it is tied high | M2 |
| LIB-06 | The AS5600 driver uses a bus handle, so a multiplexer can be added later without changing the driver | Handle in M1, multiplexer in M8 |
| LIB-07 | The protocol includes a servo number from the start | M4 |
| LIB-08 | Settings are stored separately for each servo unit | M7 |
| LIB-09 | The virtual servo can simulate several units, each with its own profile | M8 |
| LIB-10 | The public API is one documented, versioned header. Breaking changes are called out in the pull request | M4 onwards |
| LIB-11 | One Pico runs several servo units, through an I2C multiplexer or a second bus | M8 |

### Limits to plan for in M8

- Every AS5600 has the same I2C address, `0x36`. The RP2040 has two I2C controllers, so more than two units need a multiplexer (such as the TCA9548A) or the AS5600L, whose address can be changed.
- Each unit needs three GPIO pins, plus one standby pin per TB6612FNG chip.
- One AS5600 reading takes roughly 0.1 ms at 400 kHz, which limits how many units fit in one control period. This is an estimate and will be measured in M8.

## Gear motor variation (DT)

Low-cost gear motors differ from one another, and they change with age and use.

| ID | Requirement |
|---|---|
| DT-01 | Each gear motor has a physical label, recorded with every measurement |
| DT-02 | Characterisation is a scripted, repeatable procedure. Results are stored with the label and date |
| DT-03 | The plant model takes named profiles, one per gear motor and date, plus a nominal profile |
| DT-04 | SIL tests run the controller against several profiles and against randomised parameters, and it must meet its limits on all of them |
| DT-05 | Calibration is stored per unit in settings, not compiled in |
| DT-06 | On command, a servo unit can measure its own dead-band, direction and friction, and update its settings (M7) |
| DT-07 | Repeated characterisation shows how a gear motor has changed over time |

## Control and drives (DRV)

| ID | Requirement | When |
|---|---|---|
| DRV-01 | A servo unit supports position mode and velocity mode | M6 |
| DRV-02 | A servo unit counts turns continuously and reports total angle | M1 |
| DRV-03 | All units in a drive are updated in the same control period | M8 |
| DRV-04 | An optional drive layer turns vehicle motion into wheel speeds: tank, then Ackermann, then holonomic | M9 |
| DRV-05 | Simulating a whole vehicle is out of scope. To be reconsidered after M9 | n/a |

### Known difficulties

- **Backlash is inside the control loop.** The encoder is on the output shaft, so the motor can turn through the gear play before any movement is measured. In position mode this can make the servo hunt around its target.
- **Slow speeds are hard to measure.** At a 1 kHz control rate, a change of one encoder count per period already equals about 15 rpm. Velocity mode needs a longer measurement window or filtering.

## Settings

Settings hold whatever is specific to one servo unit. The same bytes are written to flash on the Pico and to a file by the virtual servo.

| Group | Contents |
|---|---|
| Header | Identifying number, format version, length |
| Identity | Unit label, gear motor profile |
| Calibration | Encoder zero offset, direction, dead-band compensation, backlash |
| Control | PID gains, maximum duty |
| Limits and safety | Angle limits, stall thresholds, link timeout |
| Checksum | CRC. If it does not match, the servo uses safe defaults |

## Command inputs (INP)

| ID | Requirement | When |
|---|---|---|
| INP-01 | Commands and telemetry use USB serial | M4 |
| INP-02 | Hobby-servo PWM input: a 1–2 ms pulse sets the position or speed. Useful with radio-control receivers | Stretch goal |
| INP-03 | UART command input. It must not use GP0 and GP1, which carry debug messages to the Debug Probe | Stretch goal |
| INP-04 | I2C command input, so another controller can drive the servo | Stretch goal |
