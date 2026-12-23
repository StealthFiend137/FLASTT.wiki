# Architecture

## Programs

```
 Control application (WPF)              Virtual servo window (WPF)
        |            |                              |
   USB serial     TCP 5600                       TCP 5601
   (protocol)     (protocol)                 (simulation control)
        |            |                              |
        v            +-----------+    +-------------+
   Real servo                    v    v
     (Pico)                 Simulation engine (C)
```

- The **control application** commands, plots and tunes a servo. It uses the same protocol for both kinds.
- The **virtual servo window** is a separate application. It shows the simulated wheel and controls the simulation, and it starts and stops the engine.
- The **simulation engine** runs the firmware's control and protocol code against a plant model. It has no window, so it can run in CI.

Both applications share one wheel component. The control application draws the angle the encoder *reported*. The virtual servo window draws the *true* shaft angle.

## The control step

All servo logic goes through one portable function, called once per control period:

```c
void servo_tick(servo_t *servo, const servo_inputs_t *in, servo_outputs_t *out);
```

On the Pico, a hardware timer sets the pace, and the inputs and outputs are real devices. In the virtual servo, a simulation loop sets the pace, and the plant model takes the place of the devices.

This code never reads a clock or touches hardware. Elapsed time is passed in with the inputs.

## Swapping drivers

Each driver has one header and two source files, such as `as5600_pico.c` and `as5600_virtual.c`. CMake chooses which one is built. Nothing is swapped while the program runs.

## Layers

```
 drive layer        tank, Ackermann, holonomic      (optional, M9)
 protocol           text commands and telemetry     (optional)
 settings           saved calibration and gains     (optional)
 servo unit core    drivers, control, calibration
```

Other projects take the core and any optional layers they need. The FLASTT firmware is one user of the library.

## Folder layout

Folders are arranged by who uses the code.

```
FLASTT/
├── flastt/              the library: all another project needs
│   ├── CMakeLists.txt
│   ├── include/flastt/      public headers
│   ├── drivers/             AS5600 and TB6612FNG
│   ├── control/             control logic and angle handling
│   ├── protocol/            commands and telemetry (optional)
│   └── settings/            saved calibration and gains (optional)
├── firmware/            the Pico project: open this folder in VS Code
│   ├── CMakeLists.txt, pico_sdk_import.cmake, .vscode/
│   └── main.c, pins and default gains
├── pc/                  C code that runs on the PC
│   ├── CMakeLists.txt
│   ├── plant/               plant model and gear motor profiles
│   ├── virtual-servo/       simulation engine and virtual drivers
│   └── tests/               unit tests and SIL scenarios
├── ui/                  C# solution
│   ├── Flastt.Ui/               control application
│   ├── Flastt.VirtualServo/     virtual servo window
│   ├── Flastt.Controls/         shared wheel component
│   ├── Flastt.Protocol/         protocol client
│   ├── Flastt.Conformance/      conformance suite
│   └── Flastt.*.Tests/          unit tests
├── tools/               logging, characterisation and plotting
├── hardware/            wiring and parts list
└── .github/             CI and pull request template
```

- **The Pico project is in `firmware/`,** so that each part of the repository holds its own build. The Raspberry Pi Pico VS Code extension looks for the project at the top of the folder that is open, so open `firmware/`, not the repository root. The project was first planned for the root, in the belief that the extension needed it there. The block that the extension marks "DO NOT EDIT" in `CMakeLists.txt` is never edited by hand.
- **`flastt/` depends on nothing else in the repository.** Another project adds that folder with `add_subdirectory` and links to `flastt`.
- **The firmware's CMake target is `flastt_firmware`,** so it does not clash with the library target `flastt`. The firmware file is `flastt_firmware.uf2`.
- **`pc/` is a separate CMake build,** because the Pico and the PC use different compilers.
- **Folders are created when first needed,** not in advance.
