# Helmet Fall Detector

An IoT safety system built with **MicroPython** on a **Raspberry Pi Pico W** that detects helmet/bike falls using motion and sound sensors, fetches GPS coordinates, sounds a local buzzer alarm, and sends an instant emergency alert via **Telegram**.

---

## About

Road accidents often become critical when emergency help is delayed. **Helmet Fall Detector** monitors acceleration, angular velocity, and impact sound in real time to recognize potential falls. When all three sensor conditions trigger simultaneously, the device captures the timestamp and location, activates an audible buzzer, and notifies a configured contact on Telegram with a Google Maps link and live sensor readings.

---

## How It Works

```mermaid
flowchart LR
    A["WiFi Connected (Bike On)"] --> B["Read MPU6050 & Mic"]
    B --> C{"All Thresholds Exceeded?"}
    C -- No --> B
    C -- Yes --> D["Read GPS (NEO-6M) & Time"]
    D --> E["Send Telegram Alert + Maps Link"]
    E --> F["Trigger Buzzer Alarm"]
```

1. **Ignition check (simulated via WiFi):** The Pico W connects to the configured WiFi network and fetches the current time (converted to **IST / UTC+5:30**) from Google's HTTP `Date` header to log the bike start time.
2. **Continuous monitoring:** Every 2 seconds, the code reads:
   - **Acceleration magnitude** (`m/s²`) from the MPU6050 accelerometer
   - **Angular velocity magnitude** (`deg/s`) from the MPU6050 gyroscope
   - **Sound level** (`0–65535` raw 16-bit ADC reading) from the electret microphone
3. **Multi-sensor validation:** A fall is declared only when acceleration, gyroscope, and sound values **all** exceed their configured thresholds.
4. **Location & alert:** The system listens on UART for a `$GPGGA` NMEA sentence from the NEO-6M GPS module (with a 10-second timeout), records the fall timestamp, sends a formatted Telegram message containing a Google Maps link and sensor readings, and pulses the buzzer.

---

## Features

- **Triple-sensor fall detection** combining accelerometer, gyroscope, and sound readings
- **GPS location lookup** via NEO-6M UART (`$GPGGA` parsing)
- **Instant Telegram notifications** using the Bot API (no external server required)
- **Local audible alert** through a buzzer
- **Automatic timestamps** synced via HTTP headers and converted to IST
- **Lightweight MicroPython codebase** — runs directly on a Raspberry Pi Pico W

---

## Hardware Components

| Component | Purpose |
| --- | --- |
| **Raspberry Pi Pico W** | Microcontroller with built-in WiFi running MicroPython |
| **MPU6050** | 3-axis accelerometer and 3-axis gyroscope (I2C, address `0x68`) |
| **Electret Microphone Module** | Detects impact noise (analog output) |
| **NEO-6M GPS Module (`GY-NEO6MV2`)** | Provides latitude and longitude over UART |
| **Buzzer** | Local audible alarm on fall detection |
| **Alert LED (Red)** *(in diagram)* | Optional visual fall indicator |
| **Bike Start LED (Blue)** *(in diagram)* | Optional visual power/WiFi indicator |
| **Breadboard & Jumper Wires** | Circuit prototyping and connections |

---

## Pin Configuration

Mappings as defined in [`main.py`](main.py):

| Component | Signal | Pico W Pin | Interface |
| --- | --- | --- | --- |
| **MPU6050** | SDA | `GP0` | `I2C(0)` |
| **MPU6050** | SCL | `GP1` | `I2C(0)` |
| **NEO-6M GPS** | TX (Pico → GPS) | `GP4` | `UART(1)` @ `9600` baud |
| **NEO-6M GPS** | RX (GPS → Pico) | `GP5` | `UART(1)` @ `9600` baud |
| **Buzzer** | Signal | `GP15` | Digital Output |
| **Electret Mic** | Analog Out | `GP26` | `ADC(26)` |

> **Note:** The circuit diagram also includes a red **Alert LED** and a blue **Bike Start LED** for visual feedback. These pins are not currently configured in `main.py`.

---

## Circuit Diagram

![Circuit Diagram](circuit_diagram.png)

---

## Project Structure

```text
Helmet-Fall-Detector-main/
├── main.py                # MicroPython firmware (sensors, GPS, WiFi, Telegram, buzzer)
├── circuit_diagram.png    # Breadboard wiring diagram (Cirkit Designer)
└── README.md              # Project documentation
```

---

## Setup & Usage

### 1. Prerequisites
- Flash **MicroPython** firmware onto your Raspberry Pi Pico W.
- Open the project in an IDE such as **Thonny**.
- Create a Telegram bot via [@BotFather](https://t.me/BotFather) to get your `BOT_TOKEN`, and obtain your recipient `CHAT_ID` (for example, via `@userinfobot`).

### 2. Wire the Hardware
Follow the [Circuit Diagram](#circuit-diagram) and verify the pins match the [Pin Configuration](#pin-configuration) table.

### 3. Configure `main.py`
Update the WiFi and Telegram settings in `main.py`:

```python
SSID = "WIFI provider name"
PASSWORD = "password"
BOT_TOKEN = "botToken"
CHAT_ID = 6046574860  # Replace with your Telegram chat ID
```

Tune the detection parameters as needed:

```python
ACC_THRESHOLD = 1       # m/s^2
GYRO_THRESHOLD = 1      # deg/s
SOUND_THRESHOLD = 1000  # Raw 16-bit ADC value (0-65535)
GPS_TIMEOUT = 10        # Seconds to wait for a GPS fix
BUZZER_DURATION = 4     # Seconds for each buzzer ON/OFF pulse
```

### 4. Run
Upload `main.py` to the Raspberry Pi Pico W. Powering the board runs `main.py` automatically and begins monitoring as soon as WiFi connects.

---

## Sample Telegram Alert

```text
Helmet Fall Detected!
Bike Start Time: 2025-05-15 15:55:39
Fall Detected Time: 2025-05-15 16:02:14
Bike Fall DetectedLocation: http://maps.google.com/?q=11.0245,77.00025
Acceleration: 14.32 m/s^2
Gyroscope: 120.50 deg/s
Sound: 18500
```

---

## Known Notes & Calibration Tips

If you are deploying or testing this project on real hardware, keep these implementation details from `main.py` in mind:

- **Hardcoded GPS coordinates:** Right after parsing the GPS fix, `main.py` currently overrides `lat` and `lon` with fixed coordinates (`11.0245`, `77.00025`). Remove those two lines to send live GPS readings.
- **Threshold calibration:** Gravity alone reads ~`9.8 m/s²`, so the default `ACC_THRESHOLD = 1`, `GYRO_THRESHOLD = 1`, and `SOUND_THRESHOLD = 1000` are intentionally sensitive for bench testing. Increase them after measuring normal riding vibrations.
- **Single-trigger latch:** Once `fall_detected` becomes `True`, it stays latched until the Pico W is reset, preventing repeated spam alerts.
- **GPS longitude parsing:** `convert_to_degrees()` splits the first 2 characters (`raw[:2]`), which works for 2-digit latitudes/longitudes (`< 100°`). Longitudes `>= 100°` require 3 degree digits in NMEA `$GPGGA` format.
- **Time sync dependency:** Timestamps rely on an HTTP request to `http://www.google.com` and convert UTC to IST (`+5:30`). If the request fails during normal monitoring, `format_time(None)` will raise an error.
- **URL encoding:** Telegram messages are sent as raw `application/x-www-form-urlencoded` text. Special characters like `&` inside a message should be URL-encoded if you customize the alert text.

---

## Future Improvements

- Replace the hardcoded coordinate override with live GPS values (and fall back cleanly when no fix is available)
- Drive the **Alert LED** and **Bike Start LED** shown in the circuit diagram
- Add a physical **cancel button** to dismiss false alarms before sending a Telegram alert
- Switch from `http://www.google.com` date parsing to MicroPython `ntptime`
- Store WiFi and Telegram credentials in a separate config file outside `main.py`
