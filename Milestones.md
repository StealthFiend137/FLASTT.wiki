# Milestones

Hardware comes first, so that the real motor is understood before it is modelled or controlled. Each milestone is made of small changes and ends with something that can be seen working.

| # | Milestone | What it teaches | Status |
|---|---|---|---|
| M0 | Project from the Pico extension's wizard: blink, print over USB and UART | Toolchain, CMake, flashing, structure of the Pico SDK | In progress |
| M1 | AS5600: raw angle, magnet status, turn counting | I2C, datasheets, registers, angle wrap-around, first fixed-point scaling | Not started |
| M2 | Motor open loop: PWM and direction through the TB6612FNG | PWM, H-bridges, brake and coast | Not started |
| M3 | Both together: fixed-rate loop, then measure dead-band, speed and backlash | Timers, loop timing, estimating speed, how the motor really behaves | Not started |
| M4 | Text protocol and a minimal control application | Protocol design | Not started |
| M5 | Plant model and virtual servo, built from the M3 data | Motor physics and simulation | Not started |
| M6 | PID: speed control, then position control | What each PID term does, and how the model differs from reality | Not started |
| M7 | Safety limits, saved settings, self-calibration, library packaging | Flash storage, defensive firmware | Not started |
| M8 | Several servo units on one Pico | Sharing buses, timing budgets | Not started |
| M9 | Drive layer: tank, then Ackermann, then holonomic | Kinematics. *An aspiration, not a commitment* | Not started |

Status values: *Not started*, *In progress*, *Done*.

## Current work

This section is how one working session hands over to the next. Each step is one pull request. When a milestone starts, its steps are listed here and agreed before any code is written. At the end of each step, its line is ticked and the pull request is linked.

**Now:** Step 4 is finished, and its [pull request](https://github.com/StealthFiend137/FLASTT/pull/4) is open for the owner to merge. Step 5 is next, and starts from `main` once that is merged.

**Steps of M0** (agreed 2026-12-22):
- [x] 1. ([d324acd](https://github.com/StealthFiend137/FLASTT/commit/d324acd), no pull request) First commit, straight to `main` as Review Workflow allows: README (with a note on line endings for Windows), MIT licence, `.gitignore`, `.gitattributes`, pull request template, `CLAUDE.md` and `.claude/settings.json`. The branch is renamed from `master` to `main`. The wiki stays on `master`, which GitHub wikis use.
- [x] 2. ([pull request 1](https://github.com/StealthFiend137/FLASTT/pull/1)) The wizard's files, as generated, in their own commit: `.gitignore` entries, `.vscode/`, `CMakeLists.txt`, `main.c` and `pico_sdk_import.cmake`, with a walk-through of `CMakeLists.txt`. The build is checked. `build/` stays out of git.
- [x] 3. ([pull request 2](https://github.com/StealthFiend137/FLASTT/pull/2)) Move the Pico project into `firmware/`: `main.c`, `CMakeLists.txt`, `pico_sdk_import.cmake` and `.vscode/`. The step was first agreed as moving only `main.c`. The owner widened it during review, to keep each part's build separate. Architecture gives the reason.
- [x] 4. ([pull request 4](https://github.com/StealthFiend137/FLASTT/pull/4)) Blink the LED and print over USB and UART. Flash it and see it working.
- [ ] 5. CI builds the firmware. Add `.clang-format` and the formatting check.
- [ ] 6. The `pc/` build with Unity, one PC test, run in CI.

**Settled when M0's steps were agreed:**
- **Commit safeguard:** tested with `git commit --dry-run`, and it prompted. No hook is needed.
- **Line endings:** `.gitattributes` stores every text file with LF (`* text=auto eol=lf`), whatever each machine's `core.autocrlf` says. It goes in the first commit, so nothing needs renormalising later. The README explains why this matters on Windows.
- **The first PC test:** `pc/CMakeLists.txt` fetches Unity with CMake's `FetchContent`, pinned to a release tag. It is built from the command line with CMake, Ninja and MSVC, and CI runs the same commands. Visual Studio can also open the folder.
- **C formatting:** on this machine, the `clang-format` that comes with Visual Studio (22.1.3). CI installs the `clang-format` pip package pinned to the same version.

## Notes

**Driver interfaces wait until M5.** In M1 and M2 the drivers call the Pico SDK directly, so that the SDK is visible while it is being learned. Separating hardware code from portable code is its own change at the start of M5.

**PID and fixed point are learned separately in M6:**

1. **M6a:** PID in `float`, one term at a time. Speed first, then position, where backlash becomes a problem.
2. **M6b:** convert the controller to fixed point, and compare the two on the same inputs.

Each controller is tried on the virtual servo, then on the real one.

## How the virtual servo is staged

| When | What is built |
|---|---|
| M5 | One servo unit and its plant model; real-time and fast modes; pause and step; load and stall faults; seeded noise; CSV trace; a few SIL tests; a window with the live wheel, readouts, and pause and step controls |
| M6 | Target and motor-side markers on the wheel; load and stall buttons |
| M7 | Safety faults, the settings file, and the full conformance suite |
| M8 | Several servo units |

## Before M0 starts

- [x] ~~Disable the MicroPico extension.~~ Not needed, and not possible: the Raspberry Pi Pico extension depends on it. MicroPico only starts in MicroPython projects (folders containing `.micropico` or `.picowgo`), so it stays inactive in this C project.
- [x] Confirm whether the board is a Pico or a Pico W. The wizard asks for this. It is a Pico (RP2040), not a Pico W.
- [x] Run the Raspberry Pi Pico extension's *New C/C++ Project* wizard, creating the project **outside** the repository. Use the name `flastt_firmware` (the library keeps the name `flastt`), the Pico board, the I2C feature, console over both USB and UART, and the Debug Probe as debugger. Leave *Use project name as entry point file name* unticked, so the main file is `main.c`. Done in `C:\Users\mark\source\scratch\flastt_firmware`, and it builds.
- [x] Create the first wiki page on GitHub, so that these draft pages can be published with their history.
- [x] Review the generated files before they are copied into the repository. Done as M0 step 2.
- [x] Check that Visual Studio has the *Desktop development with C++* workload.
