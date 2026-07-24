# Ankle-Bracelet-Monitoring-For-Prisoners-
this is about my project 
# 🔒 Smart Electronic Ankle Bracelet Monitoring System

An IoT-based electronic ankle bracelet designed to monitor prisoners under house arrest using the ESP32. The system continuously tracks the wearer's location and health status while providing alerts if the prisoner moves beyond the allowed area.

---

## 📖 Project Overview

The **Smart Electronic Ankle Bracelet Monitoring System** is a wearable IoT device developed for monitoring prisoners who are serving home detention or parole. It uses GPS technology for location tracking and a pulse sensor to monitor the prisoner's heart rate. The system is battery-powered, rechargeable, and designed to be compact and portable.

---

## ✨ Features

- 📍 Real-time GPS location tracking
- 🚨 Buzzer alert for violations
- ❤️ Heart rate monitoring using a pulse sensor
- 🔋 Rechargeable battery-powered system
- ⚡ Portable wearable design
- 🔌 On/Off power switch
- 🔄 Stable power supply using MT3608 boost converter

---

## 🛠 Components Used

| Component | Description |
|-----------|-------------|
| ESP32-WROOM-32 | Main microcontroller |
| Neo-M8N GPS Module | Real-time location tracking |
| Pulse Sensor | Heart rate monitoring |
| Buzzer | Audio alert |
| MT3608 Boost Converter | Boosts battery voltage |
| TP4056 Charging Module | Li-ion battery charging |
| 3.7V Li-ion Battery | Power source |
| Slide Switch | Power ON/OFF control |

---

## ⚙️ Working Principle

1. The ESP32 initializes all connected modules.
2. The Neo-M8N GPS module continuously provides the current latitude and longitude.
3. The ESP32 compares the current location with the predefined safe zone.
4. If the prisoner leaves the permitted area, the buzzer is activated.
5. The pulse sensor continuously measures the wearer's heart rate.
6. The MT3608 boost converter provides a stable operating voltage from the Li-ion battery.
7. The TP4056 module safely charges the battery through a USB connection.

---

## 💻 Software Used

- Arduino IDE
- ESP32 Board Package
- TinyGPSPlus Library
- Git
- GitHub

---

## 🚀 Future Improvements

- serial monitoring 
- Geofencing with map visualization
- Tamper detection
- Battery level monitoring
- Waterproof enclosure
- 3D printed enclosure

---

## 🎯 Applications

- Prisoner monitoring
- House arrest supervision
- Parole monitoring
- Patient monitoring
- Elderly safety tracking

---

## 👨‍💻 Developer

**Soham Bharat Shinde**

B.Tech in Electronics and Telecommunication Engineering (ENTC)

AISSMS Institute of Information Technology, Pune

---

## 📜 License

This project is developed for educational and research purposes only.

---

⭐ If you found this project useful, consider giving this repository a star!
