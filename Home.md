# FLASTT

FLASTT turns a low-cost TT gear motor into a closed-loop servo, using an AS5600 magnetic encoder, a TB6612FNG motor driver and a Raspberry Pi Pico (RP2040).

It has two goals:

1. **Learning.** The project is primarily a way to learn PID control and Pico programming. Work is ordered so that each step teaches one idea.
2. **Reuse.** The result is a library that other Pico projects can use, treating motor, driver channel and encoder as a single *servo unit*.

**Status: planning.** No code has been written.

## Pages

| Page | Contents |
|---|---|
| [Milestones](Milestones) | The order of work, what each step teaches, and what is being worked on now |
| [Learning Log](Learning-Log) | What has been learned so far, step by step |
| [Architecture](Architecture) | How the programs fit together, and the folder layout |
| [Requirements](Requirements) | Servo unit, library, gear motor variation and drive requirements |
| [Virtual Servo](Virtual-Servo) | Requirements for the simulated servo |
| [Coding Standards](Coding-Standards) | Rules for the C and C# code |
| [Review Workflow](Review-Workflow) | How changes are proposed, reviewed and committed |
| [Wiring](Wiring) | Power, pins and checks for the breakout boards |
| [Glossary](Glossary) | What the project's terms mean |

## Hardware

- Raspberry Pi Pico, RP2040 (no floating-point hardware)
- Low-cost TB6612FNG and AS5600 breakout boards, typical of those sold widely. The project must work with any equivalent board
- Several pre-assembled TT gear motors, each with an AS5600 and its magnet on the gearbox **output** shaft
- Bench power supply for the motors, set to **6.0 V**, the standard voltage for all measurements. The Pico is powered over USB
- Raspberry Pi Debug Probe, with its debug lead on the Pico's DEBUG pins and its serial (UART) lead on Pico pins 1, 2 and 3 (GP0, GP1 and ground)

## Open questions

None. Planning is complete, and work starts at M0 in [Milestones](Milestones).
