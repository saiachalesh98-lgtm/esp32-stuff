# Room-Exit BLE Switch Brain (ESP32 Dev Module)

An exit-aware Bluetooth Low Energy (BLE) proximity controller built on an **ESP32 Dev Module** that tracks a **Samsung Galaxy Watch 6 Classic** (`0x0075` manufacturer data) to actuate a **GPIO 13** servo (`600–2500 µs`) for room-exit switch control.

## Features

- **Manufacturer + Blacklist Filtering:** Matches `0x0075` BLE advertisements while permanently ignoring stationary TV noise (`98:06:3c:28:ce:5f`) so rotated watch MAC addresses (e.g., `60:a5:30:46:f0:e1` → `5e:bf:34:e8:c1:49`) do not break detection.
- **Noise-Resistant Median Logic:** Uses a **5-sample circular median filter** (`Med5`) with hysteresis (`inRangeRSSI = -85 dBm`, `outRangeRSSI = -88 dBm`) and a **15-second dropout reset** for signal loss past the `-100 dBm` noise floor.
- **Exit-Transition Actuation:** Toggles between calibrated ON (`65°`) and OFF (`125°`) servo angles on `InRange: 1 -> 0` transitions (with a 15-second cooldown).
- **Master Serial Control:** Supports `servo on`, `servo off`, and `status` commands over USB Serial (`115200` baud) without interrupting BLE scanning.
- **Preserved Telemetry Format:** Outputs `Raw: ... | Med5: ... | Armed: ... | InRange: ... | MAC: ...` lines to Serial Monitor.

## Hardware & Wiring

| Signal / Rail | ESP32 Dev Module | Long Run / Switchboard End | Notes |
| :--- | :--- | :--- | :--- |
| **Servo Signal** | `GPIO 13` | Servo PWM input | Add a `330 Ω` series resistor at the ESP32 end; twist with `GND` to reduce AC hum. |
| **Servo V+** | *Do not use 3.3V* | Dedicated **5V external rail** | Place a `470 µF–1000 µF` (`10V/16V`) capacitor across `5V` and `GND` near the servo. |
| **Ground** | `GND` | Shared `GND` with 5V rail | Required reference for signal integrity and brownout prevention. |
| **Test LED** | `GPIO 2` (LED sketch) | Onboard / test LED | Used only during range-verification runs. |

> **Long-run copper note:** Jumper cables are only for end connectors. For desk-to-switchboard runs, use proper copper wire (doubling thin strands on `5V`/`GND` if needed) and solder/heat-shrink splices. Keep low-voltage wiring isolated from AC mains switch hardware.

## Sketch Variants

1. **LED Range Test (Validation):** Blinks `GPIO 2` when `InRange == 1` and logs `Raw` / `Med5` / `Armed` / `InRange` / `MAC`.
2. **v1.0 Exit Servo Sketch:** Integrates `GPIO 13` servo toggling (`65°` / `125°`) with a compile-time `systemEnabled` flag.
3. **v1.1 Master Control Sketch (Current):** Adds runtime Serial commands (`servo on`, `servo off`, `status`) while keeping `servoEnabled = false` on boot until explicitly enabled.

## Configuration

Key constants in the v1.1 sketch:

```cpp
bool systemEnabled = true;
bool servoEnabled = false;              // Send "servo on" via Serial to activate

const int servoPin = 13;
const int minUs = 600;
const int maxUs = 2500;
const int angleOn = 65;                 // Swap with angleOff if mechanical travel is inverted
const int angleOff = 125;

const int inRangeRSSI = -85;
const int outRangeRSSI = -88;
const unsigned long outOfRangeTimeoutMs = 15000;
const unsigned long cooldownMs = 15000;
```

## Setup & Usage

1. Install ESP32 Arduino core support with `BLEDevice.h`, `BLEScan.h`, and `BLEAdvertisedDevice.h`.
2. Flash the **LED range test** first with the servo disconnected; confirm `InRange` flips cleanly between `1` and `0` from your desk/HQ placement.
3. Flash **v1.1**, wire the `GPIO 13` servo to the isolated `5V` rail with shared `GND`, and open Serial Monitor at **115200 baud** (line ending: **Newline** or **Both NL & CR**).
4. Send `servo on` to enable exit-triggered actuation, `servo off` to pause actuation, or `status` to inspect state flags.

## Roadmap

- Add a physical hardware toggle for master enable/disable alongside Serial control.
- Optionally split BLE scanning and switchboard actuation into two nodes (e.g., ESP-NOW) if long-run cabling becomes impractical.
- Expand `runExitToggle()` / automation hooks for additional room switches while keeping the BLE state machine decoupled.
