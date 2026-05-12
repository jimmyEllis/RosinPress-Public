# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Project Is

Firmware for an Arduino-based dual-zone rosin press controller. It manages two independently-tuned PID-controlled heating elements (Top and Bottom platens) using MAX6675 thermocouple sensors, an SSD1306 OLED display, and a 5-button keypad. All PID parameters and the target setpoint persist across reboots via EEPROM.

## Building and Flashing

This is an Arduino sketch with no Makefile or `platformio.ini`. The standard workflow is the **Arduino IDE** (open `RosinPress/RosinPress.ino`) or `arduino-cli`:

```bash
# Compile (adjust FQBN for your board, e.g. arduino:avr:nano)
arduino-cli compile --fqbn arduino:avr:uno RosinPress/

# Upload (replace /dev/ttyUSB0 with your port)
arduino-cli upload -p /dev/ttyUSB0 --fqbn arduino:avr:uno RosinPress/

# Monitor serial output (9600 baud)
arduino-cli monitor -p /dev/ttyUSB0 --config baudrate=9600
```

Required libraries (install via Arduino Library Manager or `arduino-cli lib install`):
- `AutoPID`
- `MAX6675` 
- `PinChangeInterrupt`
- `Adafruit SSD1306`
- `Adafruit GFX Library`

## Architecture

### Module Layout

The sketch is split into paired `.h` / `.ino` files. The `.h` files declare **global variables** (not just types), which are all implicitly shared across the entire sketch because the Arduino IDE concatenates all `.ino` files before compilation. There are no `extern` declarations — variables declared in one `.h` are directly visible in all other files.

| Module | Responsibility |
|---|---|
| `RosinPress.ino` | `setup()` + `loop()`: wires all modules together, owns the display refresh logic |
| `PID.h/.ino` | Declares two `AutoPID` instances (`TopPID`, `BtmPID`), all gain/output globals, PWM pin assignments (pins 5 & 6) |
| `ThermoCouple.h/.ino` | Two `MAX6675` instances sharing SO/SCK pins (10/11) with separate CS pins (2/9); sets `TC_Error` flag on fault |
| `LCD.h/.ino` | SSD1306 128×32 display over I2C at `0x3C`; helper functions `writeDoubleToDisplay` / `writeTextToDisplay` |
| `Keypad.h/.ino` | Five buttons (UP=14, DN=17, LFT=15, RGT=16, OK=7) via `PinChangeInterrupt`; tracks per-button press duration in `btnXxxPressDur` |
| `Menu.h/.ino` | Flat integer state machines for `HandleSetpoint()` and `HandleMenu()` |
| `EEPROM.h/.ino` | Fixed-address EEPROM layout (enum `blinkStates` in `EEPROM.h`); reads on boot, writes on menu exit |

### Control Flow

Each `loop()` iteration:
1. Reads one thermocouple per iteration (Top and Bottom alternate via `PID_Selectot` flag) to avoid SPI conflicts.
2. Calls `RunPID()` — stops both PIDs and zeroes PWM output if `TC_Error` is set.
3. Calls `HandleSetpoint()` and `HandleMenu()` — both are non-blocking state machines driven by the button globals (`up`, `down`, etc.) set by ISRs.
4. Refreshes the OLED every `DisplTime` (200 ms) only when neither menu nor setpoint editor is active.

### Menu State Machine

`HandleMenu()` uses a flat `step` integer (not an enum or OOP hierarchy). Top-controller parameter editing lives in steps 1–80; bottom-controller in steps 110–180. `SetFloatValue()` is a shared subroutine with its own internal `step` static variable and acceleration tiers (the longer a button is held, the larger the increment applied).

### EEPROM Address Map

Addresses are packed 4-byte `double` values at fixed offsets defined in the `blinkStates` enum in `EEPROM.h`: SETPOINT=0, KP_TOP=4, KI_TOP=8 … HYST_BTM=56. If you add a new persistent parameter, append a new entry to this enum to avoid corrupting existing stored values.

### Safety

`TC_Error` is the single fault flag. If either MAX6675 returns a negative value, `TC_Error = true` and both heaters are immediately cut to 0 via `analogWrite`. The flag clears only when a valid reading is received on the next poll.

## Key Conventions

- **Shared globals via headers**: All tuneable parameters (`KpTop`, `SetPoint`, `OutputValTop`, etc.) live in `.h` files and are mutated directly — no getters/setters.
- **Both PIDs share one setpoint**: `TopPID` and `BtmPID` both point to the same `SetPoint` variable.
- **Button state is ISR-driven**: The `bool up/down/left/right/ok` globals and `btnXxxPressDur` values are updated by `PinChangeInterrupt` callbacks. Code in `HandleMenu`/`HandleSetpoint` reads these globals directly; they are not cleared by the ISR, so menu code is responsible for consuming them.
- **No automated tests**: This is bare-metal firmware; all validation is done by flashing and observing serial output or the OLED.
