# ParkBnB Barrier Controller

ESP32 firmware for a motorised parking barrier. It measures the barrier position with an MPU6050, drives the motor through a BTS7960, and accepts commands from a local web page or Firebase.

## Features

- Open (0°) and close (90°) control
- Position sensing from the accelerometer X and Z axes, with low-pass filtering
- Stall/obstacle detection: stop, sound the buzzer for 5 s, then retry
- Security monitoring: alarm and return to 90° if the locked barrier is moved
- 15 s motor timeout and stop on sensor read failure
- Local web control page and Firebase Realtime Database integration

## Hardware and wiring

ESP32, MPU6050, BTS7960 motor driver, DC motor with a suitable power supply, buzzer, 2 LEDs.

| Signal | ESP32 GPIO |
|---|---|
| MPU6050 SDA | 21 |
| MPU6050 SCL | 22 |
| BTS7960 RPWM | 18 |
| BTS7960 LPWM | 19 |
| BTS7960 R_EN | 25 |
| BTS7960 L_EN | 26 |
| Buzzer | 27 |
| 90° / default LED | 32 |
| 0° (green) LED | 33 |

Connect the grounds of the ESP32, driver and motor supply together.

## Setup

1. Install Arduino IDE and the **esp32 by Espressif Systems** board package (3.0 or newer).
2. Install the **ArduinoJson** library.
3. Put `Final_code_PARK_FNB.ino` in a folder named `Final_code_PARK_FNB`.
4. In the sketch, set `ssid`, `password`, `DATABASE_URL` (no trailing `/`) and `BARRIER_ID`.
5. Select your board and port, then upload.
6. Open Serial Monitor at **115200 baud** and note the IP address.

> **Safety:** the motor moves the barrier to 90° automatically on startup. Keep hands and objects clear.

## Usage

Open `http://<ESP32-IP>/` from a device on the same network.

| Route | Action |
|---|---|
| `/` | Status and sensor readings |
| `/zero` | Open (0°) |
| `/ninety` | Close (90°) |
| `/stop` | Stop motor, silence buzzer, disable security monitoring |

## Firebase

All paths are under `/barriers/<BARRIER_ID>/`.

| Path | Content | When |
|---|---|---|
| `command/action` | `"OPEN"` or `"CLOSE"` (read) | Every 2 s while idle |
| `liveData` | `barrierPosition`, `positionAngle`, `buzzerActive` | Every 5 s while stopped |
| `device` | `deviceId`, `status`, `wifiConnected`, `uptimeMs` | Once at startup |

## Calibration

Values are specific to the original rig. Read the angle from Serial Monitor at each physical position and update these constants.

| Constant | Default |
|---|---|
| `ZERO_ANGLE_REFERENCE` | -72.7 |
| `NINETY_ANGLE_REFERENCE` | 6.4 |
| `ZERO_ANGLE_TOLERANCE` / `NINETY_ANGLE_TOLERANCE` | 4.0 |
| `MOTOR_SPEED` (0–255) | 80 |

## Known limitations

- Firebase commands are not cleared after execution, so an old command can override local control.
- TLS certificate validation is disabled (`setInsecure()`). Use this for testing only.
- The local web page has no authentication.
- Startup waits until Wi-Fi connects.
- Obstacle retries have no maximum count.
- `barrierPosition` reports `"MOVING"` for any position outside the 0° and 90° ranges, even when stopped.
- `device.status` is not a live heartbeat.
