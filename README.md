# 🌿 GEO MIST Monitoring App

Smart plant environment monitoring system — real-time IoT sensor tracking for temperature, humidity, and soil moisture.

---

## 📁 Project Structure

```
geomist/
├── backend/
│   ├── server.js        ← Node.js + Express + WebSocket server
│   └── package.json
└── frontend/
    ├── index.html       ← Mobile PWA app (install on phone!)
    └── manifest.json    ← PWA manifest
```

---

## 🚀 Quick Start

### 1. Install & Run Backend

```bash
cd backend
npm install
npm start
```

Server starts at: **http://localhost:3000**
WebSocket at: **ws://localhost:3000**

### 2. Open the App

Open your browser and go to: **http://localhost:3000**

On mobile, tap **"Add to Home Screen"** to install as an app.

---

## 📡 Connecting Real IoT Sensors

### Sensor Data Format (POST to /api/ingest)

Your physical sensors should send HTTP POST requests every few seconds:

```json
POST http://YOUR_SERVER_IP:3000/api/ingest
Content-Type: application/json

{
  "sensorId": "GMS-007",
  "name": "Rose Garden Sensor",
  "zone": "D",
  "plant": "Rose",
  "temperature": 24.5,
  "humidity": 68.2,
  "moisture": 55.0,
  "battery": 87,
  "rssi": -65
}
```

### Arduino / ESP8266 / ESP32 Example

```cpp
#include <ESP8266WiFi.h>
#include <ESP8266HTTPClient.h>
#include <ArduinoJson.h>
#include <DHT.h>

// WiFi credentials
const char* ssid     = "YOUR_WIFI";
const char* password = "YOUR_PASSWORD";
const char* server   = "http://192.168.1.100:3000/api/ingest";

// Sensor config
#define SENSOR_ID   "GMS-007"
#define DHT_PIN     D2
#define DHT_TYPE    DHT22
#define MOISTURE_PIN A0

DHT dht(DHT_PIN, DHT_TYPE);

void setup() {
  Serial.begin(115200);
  dht.begin();
  WiFi.begin(ssid, password);
  while (WiFi.status() != WL_CONNECTED) delay(500);
  Serial.println("WiFi connected: " + WiFi.localIP().toString());
}

void loop() {
  float temp     = dht.readTemperature();
  float humidity = dht.readHumidity();
  int raw        = analogRead(MOISTURE_PIN);
  float moisture = map(raw, 1023, 300, 0, 100);  // calibrate for your sensor

  if (!isnan(temp) && !isnan(humidity)) {
    HTTPClient http;
    http.begin(server);
    http.addHeader("Content-Type", "application/json");

    StaticJsonDocument<256> doc;
    doc["sensorId"]    = SENSOR_ID;
    doc["name"]        = "Rose Garden";
    doc["zone"]        = "D";
    doc["plant"]       = "Rose";
    doc["temperature"] = temp;
    doc["humidity"]    = humidity;
    doc["moisture"]    = moisture;
    doc["battery"]     = 90;  // read from battery ADC if available
    doc["rssi"]        = WiFi.RSSI();

    String body;
    serializeJson(doc, body);
    int code = http.POST(body);
    Serial.printf("Posted → HTTP %d\n", code);
    http.end();
  }

  delay(5000);  // send every 5 seconds
}
```

### Raspberry Pi Python Example

```python
import requests, time, json
import Adafruit_DHT
import RPi.GPIO as GPIO

SERVER = "http://192.168.1.100:3000/api/ingest"
SENSOR_ID = "GMS-008"
DHT_SENSOR = Adafruit_DHT.DHT22
DHT_PIN = 4

def read_moisture():
    # Read from ADC connected to soil sensor
    return 62.5  # placeholder

def send_reading():
    humidity, temperature = Adafruit_DHT.read_retry(DHT_SENSOR, DHT_PIN)
    moisture = read_moisture()

    if temperature and humidity:
        data = {
            "sensorId": SENSOR_ID,
            "name": "Herb Garden",
            "zone": "E",
            "plant": "Mixed Herbs",
            "temperature": round(temperature, 1),
            "humidity": round(humidity, 1),
            "moisture": round(moisture, 1),
            "battery": 100,
            "rssi": -50
        }
        resp = requests.post(SERVER, json=data)
        print(f"Sent → {resp.status_code} | Temp:{temperature:.1f}°C | Hum:{humidity:.1f}% | Moist:{moisture:.1f}%")

while True:
    send_reading()
    time.sleep(5)
```

---

## 🔌 REST API Reference

| Method | Endpoint                  | Description                     |
|--------|---------------------------|---------------------------------|
| GET    | /api/sensors              | All registered sensors          |
| GET    | /api/sensors/:id/history  | Sensor history (?hours=24)      |
| POST   | /api/ingest               | Submit sensor reading           |
| GET    | /api/alerts               | All system alerts               |
| GET    | /api/schedules            | Watering schedules              |
| POST   | /api/schedules            | Create new schedule             |
| PATCH  | /api/schedules/:id        | Update schedule                 |
| GET    | /api/health               | System health check             |

---

## 📲 App Features

| Tab        | Feature                                              |
|------------|------------------------------------------------------|
| **Sensors**  | Live card per sensor — temp, humidity, moisture, battery, signal |
| **Live**     | Real-time streaming charts per sensor (20-point buffer) |
| **Alerts**   | Critical/Warning/Info with acknowledge + badge count |
| **Schedule** | Create/toggle irrigation schedules, Water Now button |
| **Settings** | Configurable thresholds, notification toggles        |

---

## 🌐 WebSocket Events

The app connects via WebSocket for real-time push:

| Event              | Direction      | Description                   |
|--------------------|----------------|-------------------------------|
| `snapshot`         | Server → App   | Initial full state            |
| `sensor_update`    | Server → App   | Live reading update           |
| `new_alerts`       | Server → App   | Alert triggered               |
| `alerts_updated`   | Server → App   | Alert list changed            |
| `schedules_updated`| Server → App   | Schedule changed              |
| `watering_triggered`| Server → App  | Irrigation activated          |
| `ack_alert`        | App → Server   | Dismiss an alert              |
| `toggle_schedule`  | App → Server   | Enable/disable schedule       |
| `trigger_water`    | App → Server   | Manual irrigation trigger     |

---

## ☁️ Deploy to Cloud (Optional)

```bash
# Railway, Render, or Heroku
# Set environment variable: PORT=3000
# Backend serves frontend statically from /frontend folder
```

---

## 📋 Alert Thresholds (configurable in Settings)

| Metric      | Default Threshold | Alert Level |
|-------------|-------------------|-------------|
| Temperature | > 29°C            | Critical    |
| Humidity    | < 55%             | Warning     |
| Soil Moisture| < 40%            | Warning / Critical |
| Battery     | < 20%             | Info        |

---

Built by **GEO MIST** · Smart Agriculture Technology
