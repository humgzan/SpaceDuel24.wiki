# Build and Program

## 1. Current project status

The current repository contains the module files and MPLAB X project structure. The C files are empty placeholders, including `main.c`.

Implement the entry point and required module behavior before expecting a complete firmware build or hardware run.

## 2. Required tools

The shared project currently selects these values.

| Item | Value |
| --- | --- |
| Device | PIC24FJ64GA002 |
| Compiler | XC16 v2.10 |
| Device pack | Microchip PIC24F-GA-GB_DFP v1.11.479 |
| Hardware tool | Simulator in the current shared configuration |
| MPLAB X version | Record the team-agreed version |

Install the compiler and selected device pack on each computer. Select your connected programmer when working with hardware.

## 3. Open the project

1. Clone the whole repository.
2. Open the repository root in VS Code for editing and Git.
3. In MPLAB X, select **File → Open Project**.
4. Select `SpaceDuel24.X/`.
5. Check the device, compiler, and device pack in Project Properties.
6. Check that the source and header entries resolve to `code/`.

The project and source directories must remain next to each other.

## 4. Build

1. Save edited files in VS Code.
2. In MPLAB X, run **Clean and Build**.
3. Read the Output window.
4. Resolve errors and review warnings.
5. Check memory usage after adding buffers, assets, or game storage.

Use [Testing](https://github.com/humgzan/SpaceDuel24/blob/main/docs/testing.md) for test steps and result records. A successful build is one part of validation. Hardware behavior needs its own test record.

## 5. Program the board

1. Connect the agreed programmer and target board.
2. Check the wiring against [Hardware Resources](https://github.com/humgzan/SpaceDuel24/blob/main/docs/resources.md).
3. Check target power and the selected programming/debug pair.
4. Select the connected hardware tool in Project Properties.
5. Use **Make and Program Device**.
6. Confirm the result in the Output window.
7. Run the relevant hardware tests and record the outcome.

The current Simulator configuration must be changed to a supported connected tool for physical programming.

## 6. Debug

1. Select the connected debugger, or Simulator for a suitable software-only check.
2. Set a breakpoint.
3. Start **Debug Project**.
4. Use stepping and watches to inspect state.

When measuring response time, frame rate, or audio timing, run the firmware continuously. Pausing at a breakpoint changes elapsed time and execution behavior.

## 7. Add a source file

1. Create the file in the correct directory under `code/`.
2. In MPLAB X, add it to the matching logical folder under **Source Files**.
3. Add its header under **Header Files**.
4. Use relative paths and keep the source in its original location.
5. Add any required XC16 header search paths.
6. Commit the source and updated shared project configuration together.

For example, the path from `SpaceDuel24.X/` to the game source is `../code/app/game.c`.

Keep one logical folder level for each module.

## 8. Header search paths

Adding a header under **Header Files** makes it visible in the project tree. Also configure compiler search paths for headers used across modules.

The paths below are relative to `SpaceDuel24.X/`.

| Module | Include path |
| --- | --- |
| Application | `../code/app` |
| Joystick | `../code/joystick` |
| Display | `../code/display` |
| Audio | `../code/audio` |
| Drivers | `../code/drivers` |
| Board | `../code/board` |

Add the required paths to the XC16 compiler include-directory settings and rebuild. The inspected project currently has an empty compiler include-directory list.

## 9. Shared and local files

Commit source changes and related shared project changes together.

| Commit | Ignore through `.gitignore` |
| --- | --- |
| `code/` sources and headers | `SpaceDuel24.X/build/` |
| `SpaceDuel24.X/Makefile` | `SpaceDuel24.X/dist/` |
| `nbproject/configurations.xml` and `project.xml` | `SpaceDuel24.X/debug/` |
| Used MCC configuration and generated sources | `SpaceDuel24.X/.generated_files/` |
| Updated technical documents | `nbproject/private/` and `Makefile-local-*.mk` |

Review shared project changes before pushing. Discuss changes to the clock, pins, timers, or public interfaces with the affected modules.
