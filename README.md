# ESP32 Multifunction Wi-Fi Station

An ESP32-based IoT station for sensor monitoring, local control, and remote notifications. The firmware is written in C++ with ESP-IDF and uses FreeRTOS to separate application modules and exchange data asynchronously.

## Overview

The project brings together several functions in one embedded system:

- **Sensor monitoring** — collects sensor data and makes it available to other modules.
- **Display and user input** — handles the device UI and input events.
- **Network management** — manages network-related functionality and system settings.
- **Alarm handling** — processes alarm commands and coordinates alarm state.
- **Telegram integration** — provides a remote notification and control interface.
- **Local web interface** — includes an embedded HTTP interface for interacting with the station over the local network.

The firmware is organized into independent C++ modules rather than placing all application logic in `app_main()`.

## Hardware and Software

| Area | Technology |
|---|---|
| Microcontroller | ESP32 (ESP32-DOIT-DEVKIT-V1) |
| Language | C++ |
| Framework | ESP-IDF |
| Real-time operating system | FreeRTOS |
| Concurrency | FreeRTOS tasks and queues |
| Build configuration | PlatformIO, CMake |
| Network / API components | ESP-IDF networking and HTTP components |
| JSON | cJSON |

The exact peripherals depend on the hardware connected to the board.

## Architecture

At startup, `app_main()` initializes NVS, creates the message queues, constructs the application modules, and starts them.

### Main Modules

| Module | Responsibility |
|---|---|
| `InputManager` | Handles user input and sends UI events |
| `DisplayManager` | Manages display-related functionality and consumes telemetry |
| `SensorManager` | Acquires sensor data and publishes it to other modules |
| `NetworkManager` | Handles network functionality and system settings |
| `AlarmControler` | Coordinates alarm commands and alarm-related state |
| `TelegramBot` | Handles Telegram-based notifications and remote commands |

### Inter-task Communication

Modules exchange data through typed FreeRTOS queues. The queues are created centrally in `app_main()` and passed to the modules that need them.

Examples of messages exchanged:

- `SensorData` — sensor telemetry;
- `UIEvent` — user-interface events;
- `AlarmCmd` — alarm control commands;
- `SystemSettings` — system configuration updates;
- `ALarmMessage` — messages for Telegram notifications.

This design helps keep module responsibilities separate and reduces direct coupling between components. Queue lengths and message types are defined in the firmware.

## Repository Structure

```text
.
├── include/       # Module headers and project configuration
├── src/           # Application entry point and module implementations
├── lib/           # Project-local libraries/components
├── test/          # Tests
├── CMakeLists.txt
├── platformio.ini
├── partitions.csv
└── dependencies.lock
```

## Build and Upload

The project is configured for the `esp32doit-devkit-v1` board with the ESP-IDF framework through PlatformIO.

1. Install [PlatformIO](https://platformio.org/) and the required ESP32 platform/toolchain.
2. Clone this repository and open its root directory in VS Code with the PlatformIO extension, or use the PlatformIO CLI.
3. Create the local credentials configuration required by the project. The `include/credentials.h` file is intentionally excluded from version control.
4. Build the firmware:

```bash
pio run
```

5. Connect the ESP32 and upload:

```bash
pio run --target upload
```

6. Open the serial monitor:

```bash
pio device monitor
```

> **Important:** Add your own Wi-Fi and Telegram credentials locally. Never commit API tokens, passwords, or other secrets to the repository.

## Engineering Focus

This project demonstrates practical embedded C++ development, modular firmware design, and concurrent programming on a microcontroller. In particular, it explores:

- decomposing firmware into focused modules;
- using FreeRTOS tasks for independent activities;
- passing typed messages between tasks with queues;
- initializing ESP-IDF services and persistent storage;
- integrating embedded devices with network services.
