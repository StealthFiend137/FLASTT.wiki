# Learning Log

FLASTT is mainly a learning project, so this page records what has been learned, step by step. A new working session reads it before explaining anything. It can then build on what is already known, rather than repeating it or skipping it.

At the end of each step, Claude drafts the entry and the owner corrects it. The entry belongs to the owner: only they can say what they have understood.

## How to write an entry

```
### M1 step 2: reading the raw angle (PR link)

Covered:
- I2C register reads, and why the angle is split across two registers

Understood:
- what the owner says they are now comfortable with

Still unclear, or to come back to:
- open questions, and topics to explain again

Explained, but not yet practised:
- ideas that were described but not yet used in code
```

"Covered" is what the step dealt with. "Understood" is the owner's own judgement, never Claude's.

## Planning (before M0)

Covered in discussion. Nothing in this section has been practised in code.

Explained, but not yet practised:
- Software-in-the-loop (SIL) and hardware-in-the-loop (HIL) testing, and why the virtual servo is a simulation rather than an emulator
- Why the encoder on the output shaft puts gearbox backlash inside the control loop, and why that can cause hunting
- That the RP2040 has no floating-point hardware, and why fixed point is being learned gradually (M1, M3, M6b)
- Hobby-servo PWM signals, as used by RC receivers
- The AS5600's one-time "burn" commands, and why the firmware never uses them
- How the TB6612FNG's `STBY` pin switches off both channels together, and how each channel stops on its own through its direction pins, by coasting or braking
- The three stages of the magnet check: looking, measuring `OUT` with a multimeter, and reading the chip's registers (`STATUS` 0x0B, `AGC` 0x1A, `MAGNITUDE` 0x1B–0x1C). The register reads are M1's first program
- CMake, Make and Ninja, compared with `.csproj` and MSBuild. CMake describes the build, and Ninja runs the compiler. Why the CMake Tools integration was left off: the Pico extension already drives CMake and Ninja
- Git identity (the name and email in each commit, which nobody checks) is separate from credentials (proof that you may push, held by Git Credential Manager)

Still unclear, or to come back to:
- Fixed point has only been introduced. Teaching starts with angle scaling in M1.
- The owner is new to Make and CMake. Explain each part of `CMakeLists.txt` when the wizard's files are reviewed in M0.

## M0

### M0 step 1: the first commit ([d324acd](https://github.com/StealthFiend137/FLASTT/commit/d324acd), straight to `main`)

Covered:
- How `.gitattributes` fixes the line endings git stores, overriding each machine's `core.autocrlf`, and why that goes in the first commit
- Renaming the default branch from `master` to `main` before anything is pushed, and pushing with `-u` so the local branch tracks the remote one

Understood:
- Why `.gitattributes` goes in the first commit
- Renaming the default branch before the first push, and what `git push -u` does
- Line endings between Linux and Windows, and what git converts. This was unclear at first, and clear after a second explanation on 2026-12-24

Still unclear, or to come back to:
- Nothing from this step

Explained, but not yet practised:
- Fetching Unity with CMake's `FetchContent` (step 6), and pinning `clang-format` to one version on this machine and in CI (step 5)

### M0 step 2: the wizard's files ([pull request 1](https://github.com/StealthFiend137/FLASTT/pull/1))

Covered:
- The two stages of a CMake build: CMake configures and writes the build plan, then Ninja runs it
- `CMakeLists.txt` section by section, compared with `.csproj` and MSBuild: targets, `add_executable`, `target_link_libraries`, and cached settings such as `PICO_BOARD`
- Why `pico_sdk_import.cmake` is included before `project()`: the SDK has to choose the ARM compiler before CMake looks for one
- What the "DO NOT EDIT" block does: it pins the SDK, toolchain and picotool versions
- What `pico_sdk_import.cmake` and each file in `.vscode/` are for
- Why `build` is ignored, and how a leading `!` un-ignores files. The rule used here, `!.vscode/*`, turned out not to be enough, and was corrected after step 3

Understood:
- Everything covered in this step. Ignoring and un-ignoring files with `.gitignore` was new

Still unclear, or to come back to:
- Nothing from this step

Explained, but not yet practised:
- `PRIVATE`, `PUBLIC` and `INTERFACE` in CMake, which matter once the `flastt` library exists
- The `.uf2` and `.elf` files: one is for flashing (step 4), the other for the debugger

### M0 step 3: the Pico project moves into `firmware/` ([pull request 2](https://github.com/StealthFiend137/FLASTT/pull/2))

Covered:
- How CMake finds source files: only those listed in `add_executable`, relative to the folder holding `CMakeLists.txt`. SDK-style `.csproj` files include them automatically
- Seeing the configure stage fail on a missing source file, before Ninja or the compiler ran
- Where the Pico project should live. The owner questioned keeping it at the root, and a look at the extension's code showed that it only needs to be at the top of the folder open in VS Code
- How git works out renames by comparing file contents, rather than recording them, and why moved files were left unchanged
- Why the `build` pattern in `.gitignore` matches at any depth, but `.vscode/*` needed its new path
- Using a `.code-workspace` file to open several folders in VS Code, with `firmware/` listed first because the Pico extension only looks at the first folder. The owner made one with `firmware/` and the wiki, and Compile works from it. It is not committed. Whether to share one is to be decided when `flastt/` is created

Understood:
- Everything covered in this step. How `.gitignore` patterns match was unclear at first, and clear after a second explanation on 2026-12-24

Still unclear, or to come back to:
- Nothing from this step

Explained, but not yet practised:
- Adding the library from outside the project folder, with `add_subdirectory(../flastt flastt)`
- Nested `.gitignore` files, which keep each folder's rules beside its code. The owner asked about this, as the root file could grow with each language

### After M0 step 3: correcting a `.gitignore` rule ([pull request 3](https://github.com/StealthFiend137/FLASTT/pull/3))

Covered:
- Git never looks inside an ignored folder, so a file in one cannot be un-ignored on its own. The folder has to be un-ignored, with `!.vscode`
- Testing an ignore rule with a temporary global ignore file, and using `git check-ignore -v` to see which rule applies to a file

Understood:
- Why the folder itself has to be un-ignored

Still unclear, or to come back to:
- Nothing from this fix

### M0 step 4: blink, and print over USB and UART ([pull request 4](https://github.com/StealthFiend137/FLASTT/pull/4))

Covered:
- GPIO output: giving a pin to software control, making it an output, and driving it high or low
- How `stdio_init_all` registers each enabled output, so that one `printf` reaches both USB and UART
- UART sends whether or not anyone is listening, but USB output is dropped until a terminal opens the port. Seen on the board: UART began with the startup line, and USB began at `Blink 7`
- The Debug Probe as a go-between: it passes the Pico's UART to the PC as a COM port. Its port stays open when the Pico restarts, while the Pico's own USB port disappears and comes back
- BOOTSEL mode: a bootloader in the chip's ROM that appears as the `RPI-RP2` drive
- Flashing through the Debug Probe's debug connector (SWD), with the Pico extension's *Flash Pico Project (SWD)*. It needs no BOOTSEL and writes the `.elf`, so the `.elf` is not only for the debugger
- Not part of the step, but useful: C's integer types only have minimum sizes, and their names do not match C#'s. `unsigned long` is 32 bits on the Pico and on Windows, but 64 bits on 64-bit Linux, while C#'s `ulong` is always 64. This is why the project uses types such as `uint32_t`
- `printf` cannot check the types of its arguments, so `main.c` casts a `uint32_t` to `unsigned long` to match `%lu` on every compiler

Understood:
- Everything covered in this step

Still unclear, or to come back to:
- Nothing from this step

Explained, but not yet practised:
- Flashing over USB with the `.uf2`: copying it to the `RPI-RP2` drive, or using the extension's Run button, which uses `picotool`. The firmware now on the board lets the Run button restart it into BOOTSEL mode, so the physical button is rarely needed
- Using the debugger, through the same SWD connection
- `PRIu32` from `<inttypes.h>`, the alternative to the cast
