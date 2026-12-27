# Kayts Labs

**Hardware R&D workshop, led by an embedded systems engineer with 12 years of experience.**
We build device prototypes: electronics, ESP32 and STM32 firmware, Raspberry Pi software and 3D-printed enclosures, for clients worldwide.

**Website:** <https://scorp122.github.io>

## Projects

<a href="https://github.com/scorp122/pip-rover"><img src="https://raw.githubusercontent.com/scorp122/pip-rover/main/docs/preview/sheet_misc.png" alt="Screens of Pip, the cartoon robot" width="400"></a> <a href="https://github.com/scorp122/pip-rover"><img src="https://raw.githubusercontent.com/scorp122/pip-rover/main/mech/renders/01_front_three_quarter.png" alt="Render of the rover body" width="400"></a>

| Project | Status |
|---|---|
| [**Pip, a cartoon robot**](https://github.com/scorp122/pip-rover)<br>ESP32-S3 with an animated face, IMU, GPS, camera vision and a phone remote, plus a printable rover body. ESP-IDF, LVGL. | [![CI](https://github.com/scorp122/pip-rover/actions/workflows/ci.yml/badge.svg)](https://github.com/scorp122/pip-rover/actions)<br>Electronics run on the board; body designed, not built yet |
| [**Robot Node**](https://github.com/scorp122/robot-node)<br>Android phone as the onboard computer of a drone or rover: MAVLink flight control, on-device object detection and a web ground station. | [![Build](https://github.com/scorp122/robot-node/actions/workflows/build.yml/badge.svg)](https://github.com/scorp122/robot-node/actions)<br>APK built and core tested on every push |
| [**Grow box controller**](https://github.com/scorp122/growbox-controller)<br>Climate and watering control with a web dashboard, Telegram bot, SD card logging and fail-safe outputs. ESP-IDF, FreeRTOS. | [![CI](https://github.com/scorp122/growbox-controller/actions/workflows/ci.yml/badge.svg)](https://github.com/scorp122/growbox-controller/actions)<br>Control logic tested on every push |

**Small demos**

| Project | Status |
|---|---|
| [**ESP32-S3 Wi-Fi scanner**](https://github.com/scorp122/esp32-wifi-scanner)<br>Non-blocking C++ firmware with safe JSON output. Includes a bug that only the real board showed. | [![CI](https://github.com/scorp122/esp32-wifi-scanner/actions/workflows/ci.yml/badge.svg)](https://github.com/scorp122/esp32-wifi-scanner/actions)<br>Tested on a real board |
| [**Raspberry Pi temperature logger**](https://github.com/scorp122/raspberry-pi-temperature-logger)<br>Python service with SQLite, MQTT and fan control that keeps its readings through network outages. | [![CI](https://github.com/scorp122/raspberry-pi-temperature-logger/actions/workflows/ci.yml/badge.svg)](https://github.com/scorp122/raspberry-pi-temperature-logger/actions)<br>61 tests, simulated hardware |
| [**Sensor board enclosure**](https://github.com/scorp122/sensor-board-enclosure)<br>Parametric two-part case that checks its own fit on every build. STEP and STL included. | [![CI](https://github.com/scorp122/sensor-board-enclosure/actions/workflows/ci.yml/badge.svg)](https://github.com/scorp122/sensor-board-enclosure/actions)<br>Geometry checked, not printed yet |

These are our own projects, not client work. Built with [Claude](https://claude.com/claude-code).

## How we work

- **Questions first**, so we agree on exactly what you will get
- **Everything is yours to keep:** source code or CAD files, with a short guide
- **Honest test report:** what was tested, how, and what still needs checking on your hardware
- **Built with Claude:** we use AI tools together with automated builds and tests

**Tools:** C, C++, Python, ESP-IDF, FreeRTOS, LVGL, PlatformIO, Arduino, MQTT, SQLite, Linux, systemd, Fusion 360, CadQuery, Blender, GitHub Actions

**Languages:** English (written), Russian, Armenian

## Contact

Write to <andranikfreelance1@gmail.com>, or [open an issue here](https://github.com/scorp122/scorp122/issues/new) with your board, what it should do and what you have so far. Issues are public, so please leave out passwords and private details.
