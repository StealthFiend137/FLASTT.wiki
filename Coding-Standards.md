# Coding Standards

Everything on this page has been agreed.

## All code

- Code is written to be read. The plain version is preferred to the clever one
- Comments explain why, not what
- Names include units: `angle_counts`, `AngleDeg`, `duty_permille`
- Warnings are treated as errors in our own code, but not in the Pico SDK or other third-party code. C code is also built with `-Wconversion` where the compiler supports it
- Formatting is automatic and checked in CI

## C

- Firmware is written in C with the Pico SDK, and opens and builds in the Raspberry Pi Pico VS Code extension
- Shared code is standard C11 and compiles with ARM GCC and MSVC
- Shared code does not include Pico SDK headers, read a clock or touch hardware. This applies from M5
- No global state. Functions take a pointer to the instance they work on
- No `double` in firmware. Control code uses `float` in M6a and fixed point from M6b
- No dynamic memory allocation in firmware
- Fixed-width integer types, such as `int32_t`
- Interrupt handlers only record that something happened. The main loop does the work
- The library contains no pin numbers. They are passed in through the config struct. The FLASTT firmware keeps its own pins and default gains in one header
- Each header begins by saying what the module is responsible for
- Formatting: `.clang-format`. Unit tests: Unity

### Fixed point

A fixed-point number is an integer with an agreed scale. In Q16.16, the stored value is the real value multiplied by 65,536, so 1.5 is stored as 98,304.

- Every fixed-point variable states its format.
- Multiplication uses a 64-bit intermediate value.
- Results that could overflow are limited, not allowed to wrap.

## C#

- The applications use C#, .NET and WPF
- Target .NET 11, supported until November 2028
- MVVM with CommunityToolkit.Mvvm. Code-behind is only for visual work, such as drawing the wheel or feeding plots
- Nullable reference types enabled for every project
- Package versions are kept in `Directory.Packages.props`
- The UI thread never waits on communication. A background task reads telemetry, and the display updates about 30 times a second. Recordings keep every sample
- Formatting: `.editorconfig`. Tests: xUnit. Plots: ScottPlot
