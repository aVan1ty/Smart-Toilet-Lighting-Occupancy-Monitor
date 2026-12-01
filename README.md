# Smart Toilet Lighting & Occupancy Monitor

[![Python 3.8+](https://img.shields.io/badge/Python-3.8%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Platform: ESP32](https://img.shields.io/badge/Hardware-ESP32-E7352C?logo=espressif&logoColor=white)](https://www.espressif.com/)
[![Zero External Dependencies](https://img.shields.io/badge/Dependencies-Standard%20Library-00C853)](#running-locally)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

An embedded systems project (Sistem Tertanam, Group 8) built around an ESP32 microcontroller, an HLK-LD2410C mmWave presence radar sensor, and a 1-channel relay module. A local Python HTTP bridge polls each ESP32 node and serves a browser dashboard for monitoring stall occupancy and switching lights automatically or manually.

## Features

- Tracks multiple ESP32 units in a single dashboard, reporting room occupancy, lamp state, active mode, state duration, detection count, Wi-Fi RSSI, and online status.
- Supports three lamp control modes per room: `AUTO` (driven by the mmWave radar), `ON` (forced on), and `OFF` (forced off).
- Includes a `SIM` simulation mode backed by `rooms.example.json` so the full dashboard and API can be tested without physical ESP32 hardware.
- Logs occupancy changes and mode transitions with timestamps in a live activity feed.
- Includes 8 preset UI themes (such as Manga/Comic, Cyberpunk Neon, Retro 8-Bit Arcade, Matrix Terminal, Nordic Frost, and Dracula) along with a custom theme editor and JSON export/import.
- Provides hardware pinout details and a ready-to-copy ESP32 sketch inside the dashboard's technical reference tab.

## Architecture

```mermaid
flowchart LR
    ESP["ESP32 + HLK-LD2410C + Relay<br/>(GET /status & GET /control)"]
    PY["web_bridge.py<br/>(HTTP server & 1s poller on :8080)"]
    JSON[("rooms.json<br/>(Persisted room state)")]
    UI["sisnam.html<br/>(Dashboard & Theme Studio)"]

    ESP <-->|"1s polling & mode commands"| PY
    PY <-->|"Load / atomic save"| JSON
    PY <-->|"GET /state & POST API"| UI
```

## Hardware & Pinout

| Component | Module Pin | ESP32 Pin | Notes |
| :--- | :--- | :--- | :--- |
| HLK-LD2410C (mmWave radar) | `VCC`, `GND`, `OUT` | `5V`, `GND`, `GPIO 27` | `HIGH` (3.3V) on human presence (`INPUT_PULLDOWN`) |
| 1-Channel Relay Module | `VCC`, `GND`, `IN` | `5V`, `GND`, `GPIO 26` | Active-low control (`RELAY_ON = LOW`, `RELAY_OFF = HIGH`) |

## Project Structure

```text
.
├── sisnam.html          # Single-file web dashboard, activity log, wiring guide, and theme editor
├── web_bridge.py        # Multi-threaded HTTP server and 1s ESP32 background poller (port 8080)
├── sisnam_esp32.ino     # Arduino sketch for ESP32 nodes (port 80)
├── rooms.example.json   # Sample room configuration used to seed simulation mode
├── .gitignore
└── LICENSE
```

When `web_bridge.py` starts without a `rooms.json` file, it initializes `rooms.json` from `rooms.example.json`. `rooms.json` is gitignored so local device IPs and state stay out of version control.

## Running Locally

### 1. Start the Python bridge

Python 3 is required. `web_bridge.py` uses only the Python standard library, so no `pip install` step is needed.

```bash
git clone https://github.com/aVan1ty/Sisnam.git
cd Sisnam
python web_bridge.py
```

Open `http://localhost:8080` in a browser. Two simulated demo rooms are loaded automatically on first launch.

### 2. Flash the ESP32 firmware (optional for live hardware)

1. Open `sisnam_esp32.ino` in the Arduino IDE.
2. Update the Wi-Fi credentials near the top of the sketch:
   ```cpp
   const char* ssid = "YOUR_WIFI_SSID";
   const char* pass = "YOUR_WIFI_PASSWORD";
   ```
3. Wire the HLK-LD2410C `OUT` pin to `GPIO 27` and the relay `IN` pin to `GPIO 26`.
4. Upload the sketch to the ESP32 and check the Serial Monitor at `115200` baud for its assigned IP address.
5. Add the room in the dashboard using that IP address with source set to live hardware (`LIVE`).

## API Reference

### Bridge server (`web_bridge.py`, port `8080`)

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/` | Serves `sisnam.html` |
| `GET` | `/state` | Returns all rooms and current states as JSON |
| `POST` | `/rooms/add` | Adds a room (`{ name, ip, source }`) |
| `POST` | `/rooms/edit` | Updates a room (`{ id, name?, ip?, source? }`) |
| `POST` | `/rooms/delete` | Deletes a room (`{ id }`) |
| `POST` | `/control` | Sets lamp mode (`{ id, mode: "AUTO" \| "ON" \| "OFF" }`) |
| `POST` | `/sim` | Toggles simulated presence (`{ id, presence }`) |

### ESP32 node (`sisnam_esp32.ino`, port `80`)

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/status` | Returns `{ presence, lamp, mode, rssi, ip }` |
| `GET` | `/control?mode=AUTO\|ON\|OFF` | Switches relay mode directly on the node |

## Contributors

Built by Group 8 for Embedded Systems (Sistem Tertanam) coursework.

## License

Licensed under the [MIT License](LICENSE).
