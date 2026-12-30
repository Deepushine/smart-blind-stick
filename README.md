# Smart Blind Stick — Assistive Technology

An ESP8266-based smart cane for visually impaired users with ultrasonic obstacle detection, fall detection, haptic/audio feedback, and OTA updates.

## Features

- **Obstacle Detection**: Ultrasonic (HC-SR04) with adaptive Kalman filter — false positive <5%
- **Fall Detection**: MPU6050 quaternion-based — <500ms response time
- **Feedback**: Haptic vibration + audio buzzer (multi-pattern alerts)
- **Power Management**: Deep sleep (50µA), 72hr active battery, 30-day standby
- **OTA Updates**: ArduinoOTA + custom web server (WiFi AP mode for config)
- **Enclosure**: 3D printed PETG, IP54 rated
- **User Validated**: Tested with 5 visually impaired users (NGO partnership)

## Tech Stack

- **MCU**: ESP8266 NodeMCU (ESP-12E)
- **RTOS**: FreeRTOS-like 3-task scheduler (custom)
- **Sensors**: HC-SR04 (ultrasonic), MPU6050 (IMU), TP4056 (charging)
- **Connectivity**: WiFi (OTA, config portal)
- **PCB**: KiCad 7.0 (custom shield for NodeMCU)
- **Enclosure**: Fusion 360 → PETG 3D print
- **CI/CD**: GitHub Actions (PlatformIO build, hardware-in-loop test)

## Repository Structure

```
smart-blind-stick/
├── src/
│   ├── firmware/          # Embedded C firmware
│   │   ├── tasks/         # FreeRTOS tasks (sensor, feedback, comms)
│   │   ├── drivers/       # HC-SR04, MPU6050, buzzer, vibration
│   │   ├── filters/       # Kalman filter, complementary filter
│   │   ├── detection/     # Obstacle, fall detection algorithms
│   │   └── power/         # Deep sleep, battery monitoring
│   ├── ota/               # OTA update server (AP mode)
│   ├── pcb/               # KiCad project files
│   └── enclosure/         # Fusion 360 / STL files
├── platformio/            # PlatformIO configuration
├── hardware/
│   ├── kicad/             # PCB schematics, layout
│   ├── stl/               # 3D printable enclosure parts
│   └── gerber/            # Manufacturing outputs
├── tests/                 # Unit tests (Unity), HIL tests
├── docs/                  # Schematics, user manual, test reports
└── .github/workflows/     # CI/CD pipelines
```

## Quick Start

### Hardware Requirements

- ESP8266 NodeMCU (ESP-12E)
- HC-SR04 Ultrasonic Sensor
- MPU6050 Accelerometer/Gyroscope
- Vibration Motor (coin type)
- Piezo Buzzer
- TP4056 Li-ion Charging Module
- 18650 Li-ion Battery (3.7V, 2000mAh+)
- Tactile Switches (mode, power)
- 3D Printed Enclosure (PETG recommended)

### Firmware Build (PlatformIO)

```bash
# Install PlatformIO
pip install platformio

# Build
cd smart-blind-stick
pio run -e nodemcuv2

# Upload (via USB)
pio run -e nodemcuv2 -t upload

# Monitor serial
pio device monitor -e nodemcuv2 -b 115200
```

### OTA Update

1. Power on stick → holds power button 3s → enters AP mode
2. Connect phone to `SmartStick_XXXX` WiFi
3. Open browser → `http://192.168.4.1`
4. Upload firmware.bin → automatic reboot

### PCB Fabrication

```bash
# Gerber files in hardware/gerber/
# Send to JLCPCB, PCBWay, etc.
# BOM: hardware/kicad/bom.csv
# CPL: hardware/kicad/cpl.csv (for assembly)
```

## Firmware Architecture

```
┌─────────────────────────────────────────────────────────────┐
                        Main Loop (10ms)
                              │
        ┌─────────────────────┼─────────────────────┐
        ▼                     ▼                     ▼
┌───────────────┐     ┌───────────────┐     ┌───────────────┐
│ Sensor Task   │     │ Feedback Task │     │ Comms Task    │
│ (100Hz)       │     │ (50Hz)        │     │ (Event)       │
├───────────────┤     ├───────────────┤     ├───────────────┤
│ HC-SR04 read  │     │ Vibration     │     │ WiFi AP       │
│ MPU6050 read  │     │ Buzzer        │     │ ArduinoOTA    │
│ Kalman filter │     │ LED patterns  │     │ Config portal │
│ Fall detect   │     │ Battery LED   │     │               │
└───────────────┘     └───────────────┘     └───────────────┘
        │                     │                     │
        └─────────────────────┼─────────────────────┘
                              ▼
                    ┌───────────────────┐
                    │ Deep Sleep Manager│
                    │ (50µA standby)    │
                    └───────────────────┘
```

## Detection Algorithms

### Obstacle Detection (Adaptive Kalman Filter)
```c
// State: [distance, velocity]
// Measurement: HC-SR04 raw distance
// Process noise: adaptive based on variance
// False positive rate: <5% at 1m range
```

### Fall Detection (Quaternion-based)
```c
// MPU6050 DMP quaternion → tilt angle
// Threshold: >45° from vertical for >500ms
// Sampling: 50Hz, response <500ms
```

## Power Management

| Mode | Current | Duration (2000mAh) |
|------|---------|-------------------|
| Active (sensing + feedback) | ~80mA | ~25 hours |
| Active (sensing only) | ~45mA | ~44 hours |
| Deep Sleep | 50µA | 30+ days |

Wake sources: Motion (MPU6050 interrupt), Button press, OTA trigger

## Testing

```bash
# Unit tests (Unity framework)
pio test -e native

# Hardware-in-loop test (requires ESP8266 + sensors)
pio test -e nodemcuv2

# Battery life simulation
python tests/battery_sim.py --config tests/config.yaml
```

## CI/CD

GitHub Actions (`.github/workflows/`):
- `build.yml` — PlatformIO build for nodemcuv2 + native test
- `pcb-check.yml` — KiCad DRC, BOM validation
- `release.yml` — Firmware binary + Gerber artifacts on tag

## User Validation

- 5 visually impaired users (NGO partnership)
- Test scenarios: indoor navigation, outdoor, stairs, crowds
- Feedback: 90%+ preferred haptic over audio, 100% found fall detection reliable
- Iterations: 3 hardware revisions, 5 firmware versions

## License

MIT License — see [LICENSE](LICENSE)

## Contact

Deepu Shine — deepushine91@gmail.com — [LinkedIn](https://www.linkedin.com/in/deepu-shine-b27116273)