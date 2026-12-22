# Smart-Waste-Management
# ♻ Smart Waste Management & Bin Level Detection System

### IoT-Based Smart Bin Monitoring System

## 📌 Project Overview

The Smart Waste Management System is an IoT-based project designed to monitor the garbage level inside a dustbin and provide real-time information through a web dashboard.

The system uses an ESP32 microcontroller and different sensors to monitor bin fill level, temperature, humidity, and gas sensor readings.

## 🎯 Objectives

- Monitor garbage level automatically.
- Detect bin fill percentage.
- Monitor temperature and humidity.
- Read gas sensor values.
- Display real-time data on a web dashboard.
- Provide visual and audio alerts using LEDs and a buzzer.

## 🛠 Components Used

- ESP32 DevKit C V4
- HC-SR04 Ultrasonic Sensor
- DHT22 Temperature and Humidity Sensor
- MQ-2 Gas Sensor
- Green LED
- Yellow LED
- Red LED
- Buzzer
- Wokwi Simulator

## 💻 Technologies Used

- Arduino C++
- HTML
- CSS
- JavaScript
- MQTT Protocol
- HiveMQ MQTT Broker
- Wokwi Simulator

## ⚙️ Working Principle

1. The ultrasonic sensor measures the distance between the sensor and the garbage.
2. The ESP32 calculates the bin fill percentage.
3. The DHT22 measures temperature and humidity.
4. The MQ-2 sensor provides raw gas readings.
5. The ESP32 sends sensor data through MQTT.
6. HiveMQ transfers the data to the web dashboard.
7. The dashboard displays live sensor information.

## 📊 Bin Status Conditions

| Fill Percentage | Status |
|---|---|
| Below 50% | LOW |
| 50% – 79% | MEDIUM |
| 80% and above | FULL |

## 🌐 Dashboard Features

- 🗑 Bin Fill Level
- 🚦 Bin Status
- 🌡 Temperature
- 💧 Humidity
- ☁ Gas Sensor Reading
- 🟢 MQTT Connection Status
- 🕒 Last Updated Time

## 🔌 MQTT Configuration

**Broker:** broker.hivemq.com

**Port:** 1883 (ESP32)

**WebSocket Port:** 8884 (Dashboard)

**Topic:** `smartwaste/demo12345/bin01/data`

## 🧪 Simulation

This project is developed and tested using the Wokwi online simulator without physical hardware.

## 🚀 Future Enhancements

- Cloud-based data storage
- Mobile application integration
- Multiple smart bin monitoring
- Waste collection route optimization
- Email or mobile notifications

## 👨‍💻 Author

Smart Waste Management & Bin Level Detection System

## 📄 License

This project is created for educational purposes.
