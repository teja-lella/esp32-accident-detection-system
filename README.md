# esp32-accident-detection-system
ESP32 based accident detection system using sensors and wireless communication to detect vehicle crashes and send emergency alerts.

The system monitors acceleration continuously. If a sudden high acceleration is detected, the system assumes a crash and sends the GPS location.

---

## Hardware Used

Microcontroller
- ESP32 / STM32

Sensors
- MPU6050 IMU Sensor

GPS Module
- NEO-6M GPS

Communication
- WiFi / GSM (optional)

---

## System Architecture

MPU6050 (I2C)
        │
        ▼
Microcontroller (ESP32 / STM32)
        │
        ▼
Accident Detection Algorithm
        │
        ▼
GPS Location
        │
        ▼
Alert Message

---

## Interfaces

MPU6050 → I2C  
GPS → UART  

---

## Project Structure

accident-detection-system
│
├── docs
│ └── project_spec.md
│
├── firmware
│
├── drivers
│
├── hardware
│
├── test
│
└── README.md
---

## System Output

Example alert message:

ACCIDENT DETECTED  
Latitude : 13.0827  
Longitude : 80.2707  

---

## Future Improvements

- Add GSM alert
- Add mobile app
- Add cloud logging
- Add crash severity detection

---
