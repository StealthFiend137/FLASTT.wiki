# Virtual Servo

The virtual servo stands in for the real one, so that the control application, tests and control logic can be developed without hardware. [Milestones](Milestones) shows when each part is built.

Everything on this page has been agreed. Dropped items stay listed, so that IDs never change meaning.

## Purpose and scope

| ID | Requirement |
|---|---|
| VS-01 | It stands in for the real servo for UI development, protocol and fault testing, and control-logic development. Its accuracy improves in stages (see below) |
| VS-02 | It runs without any hardware. Windows is required. Linux is kept possible: platform-specific code is isolated, and CI builds the engine on both |
| VS-03 | It is called the *virtual servo*. It does not run the Pico's `.uf2` file or reproduce the RP2040 |
| VS-04 | Its results are evidence for logic and behaviour only. Claims about real performance need bench data in the pull request, and its plots are always labelled as virtual |

**Accuracy stages (VS-01)**

1. **Behavioural:** moves in roughly the right way. Enough for UI and protocol work.
2. **Qualitative:** overshoot, dead-band and stalls look right. Needed before PID work in M6.
3. **Quantitative:** gains tuned here work on the real servo with little change. A stretch goal.

## Interface

| ID | Requirement |
|---|---|
| VS-05 | It uses the same protocol as the real servo. The specification in this wiki is the reference for both |
| VS-06 | It listens on TCP port 5600, on this computer only by default. The port can be changed with `--port` |
| VS-07 | *Dropped:* appearing as a COM port |
| VS-08 | It copies the firmware's documented behaviour when the link is lost. That behaviour is decided in M7 |
| VS-09 | Its identity reply says that it is virtual. Logs, recordings and plots use this for labelling |
| VS-10 | It accepts one protocol client at a time. A second client gets an error and is disconnected |

## Shared code

| ID | Requirement |
|---|---|
| VS-11 | It uses the firmware's own control and protocol code, through `servo_tick()` |
| VS-12 | Virtual drivers replace the real ones when the program is built |
| VS-13 | Shared code is standard C11 and compiles with ARM GCC and MSVC. Control code moves to fixed point in M6b. Firmware code never uses `double` |
| VS-14 | It uses the firmware's control rate, chosen in M3. Shared code never reads a clock |
| VS-15 | Settings are saved to a file, in the same format as the Pico's flash |

## Plant model

| ID | Requirement |
|---|---|
| VS-16 | It models the DC motor, friction, the 1:48 gearbox, backlash and an external load. Motor inductance is left out unless measurements show it matters |
| VS-17 | It models the AS5600's resolution, noise, filter delay, reading time and magnet status. Error from an off-centre magnet is added only if M1 shows it |
| VS-18 | It models the TB6612FNG using average voltage, not individual PWM pulses, and includes the decay mode chosen in M2 |
| VS-19 | Each profile is a text file with units in the parameter names. Every value says whether it was measured or estimated |
| VS-20 | The same seed always gives the same run |
| VS-21 | The equations are documented in this wiki, and the code follows them term by term |
| VS-34 | The plant model uses `double`, because it never runs on the Pico |
| VS-35 | It takes several fixed steps within each control period |
| VS-36 | Each servo unit has its own plant model and profile |
| VS-37 | A profile is checked by replaying a recording from M3 and reporting the difference |

## Time and faults

| ID | Requirement |
|---|---|
| VS-22 | Real-time mode is the default |
| VS-23 | Fast mode runs as quickly as possible. SIL tests call the code directly, without networking |
| VS-24 | The simulation can be paused, stepped one control period at a time, and resumed |
| VS-25 | Faults can be injected. Load and stall come in M5. Encoder errors, magnet faults, a disconnected motor and link loss come in M7. Supply sag comes later |
| VS-26 | Simulation controls and faults use a separate channel on TCP port 5601, never the servo protocol |
| VS-38 | SIL tests can trigger a fault at an exact simulated time |

## Testing

| ID | Requirement |
|---|---|
| VS-27 | The engine runs without a window and returns a non-zero exit code on failure |
| VS-28 | The same conformance suite runs against both servos. CI runs it on the virtual one. A person starts it at the bench for the real one, after confirming that the unit is clear to move |
| VS-29 | SIL scenarios are C tests with explicit limits, such as settling time and overshoot |
| VS-30 | The true shaft angle and other internal values are available only on the control channel |

## Operation

| ID | Requirement |
|---|---|
| VS-31 | It has its own WPF window, separate from the control application, with a live wheel, readouts and simulation controls. The engine can run without the window |
| VS-32 | It logs commands and faults to a file, and can record every control period to CSV |
| VS-33 | Code used only by the virtual servo is kept apart from firmware code |

**The wheel (VS-31)** has one marked spoke, because identical spokes can appear to turn backwards at speed. From M6 it also shows the target, and the position of the motor side of the gears, which makes backlash visible. The control application shows the same wheel for a real servo, without the motor-side marker.
