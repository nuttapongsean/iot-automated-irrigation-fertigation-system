# IoT Automated Irrigation & Fertigation System

An ESP8266-based automated system for irrigation (watering) and fertigation (fertilizer application), integrated with the **NETPIE** IoT platform for remote monitoring and control.

## 🌟 Features

- **Automated Irrigation**: Automatically activates the water pump based on soil moisture levels.
- **Manual Overrides**: Remotely control water and fertilizer relays via NETPIE.
- **Environmental Monitoring**: Tracks real-time temperature, humidity, and soil moisture.
- **Cloud Connectivity**: Syncs data and receive commands through the NETPIE.io platform.
- **Live Status Feed**: Publishes sensor data every 2 seconds.

## 🛠️ Hardware Requirements

- **Microcontroller**: ESP8266 (e.g., NodeMCU or WeMos D1 Mini).
- **Sensors**:
  - DHT22 (Temperature & Humidity)
  - Analog Soil Moisture Sensor
- **Actuators**:
  - 2-Channel Relay Module (for Water Pump and Fertilizer system)
- **Pins Used**:
  - `D4`: DHT22 Data
  - `A0`: Soil Moisture Analog Input
  - `Pin 16 (D0)`: Fertilizer Relay
  - `Pin 5 (D1)`: Water Relay
  - `Built-in LED`: Connection Status Indicator

## 💻 Software & Libraries

The following libraries are required to compile this project:

- `ESP8266WiFi`: ESP8266 core library.
- `MicroGear`: For NETPIE.io communication.
- `DHT sensor library`: By Adafruit (for DHT22).
- `CMMC_Blink` & `CMMC_Interval`: Helper libraries for non-blocking timing and status indication.

## ⚙️ Configuration

Before uploading to your ESP8266, update the following credentials in `main.ino`:

```cpp
const char* ssid     = "YOUR_WIFI_SSID";
const char* password = "YOUR_WIFI_PASSWORD";

#define APPID   "YOUR_NETPIE_APPID"
#define KEY     "YOUR_NETPIE_KEY"
#define SECRET  "YOUR_NETPIE_SECRET"
#define ALIAS   "YOUR_DEVICE_ALIAS"
```

## 🎮 Controls (via NETPIE)

The system responds to the following string commands:

| Command | Action |
| :--- | :--- |
| `ON` | Turn Fertilizer Relay ON (Manual Mode) |
| `OFF` | Turn Fertilizer Relay OFF (Switch back to Auto Mode) |
| `WaterON` | Turn Water Relay ON (Manual Mode) |
| `WaterOFF` | Turn Water Relay OFF (Switch back to Auto Mode) |
| `AutoON` | Enable Automatic Watering Mode |
| `AutoOFF` | Disable System (Shut down all relays) |

### Automatic Watering Logic
When in **Auto Mode**, the water pump will activate if the soil moisture value exceeds `500` (threshold calibrated for specific sensors).

## 📡 Data Topics

Sensor data is published to:
- `/gearname/{ALIAS}/temp`
- `/gearname/{ALIAS}/humid`
- `/gearname/{ALIAS}/soil`

---
*Developed for smart agriculture applications.*
