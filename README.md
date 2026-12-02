# ESP32 Multifunction Wi-Fi Station

A multifunctional IoT telemetry and control station built for **ESP32** using **C++**, **ESP-IDF**, and **FreeRTOS**. The firmware combines a local embedded web interface with remote **Telegram Bot** control and real-time notifications over HTTPS.

## Key Features

* **Telegram Bot Integration:** Remote monitoring, instant alerts, and command execution via the Telegram Bot API using ESP-IDF HTTPS client and `cJSON` payload parsing.
* **Embedded Web Server:** Local HTTP server serving static frontend assets (dashboard, telemetry, and device configuration pages) compiled directly into the firmware binary.
* **Concurrent FreeRTOS Architecture:** Non-blocking execution powered by FreeRTOS tasks and queues to isolate network I/O, Telegram polling, HTTP request handling, and hardware peripheral updates.
* **JSON Data Pipeline:** Structured telemetry serialization and configuration updates powered by the `cJSON` component for both local REST endpoints and remote bot commands.
* **Modular Peripheral Control:** Object-oriented C++ hardware abstraction for sensor telemetry acquisition, actuator/relay switching, and status indicators.

## Tech Stack

* **Languages:** C++17, HTML/CSS/JS (embedded web assets)
* **Framework & RTOS:** ESP-IDF, FreeRTOS (tasks, queues, synchronization primitives)
* **Libraries & Protocols:** `cJSON`, ESP HTTP Server, ESP HTTP Client (TLS/HTTPS), Wi-Fi (STA/AP)
* **Build System:** PlatformIO / CMake

## Architecture Overview

1. **Network & Connectivity Layer:** Manages Wi-Fi connection lifecycle, automatic reconnection, and TLS sessions for external API communication.
2. **Control & Interface Layer:** Runs two parallel control channels — an on-device HTTP server for local LAN access and a Telegram Bot task for remote access from anywhere.
3. **Hardware & Telemetry Layer:** Polls connected sensors and controls output peripherals via clean C++ interfaces without blocking network tasks.

## Build & Flash

1. Configure your Wi-Fi credentials and Telegram Bot token in the project configuration/credentials header (excluded from version control).
2. Build and flash the firmware using PlatformIO CLI:
   ```bash
   pio run --target upload
   pio device monitor