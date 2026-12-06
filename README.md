# AirDrop | Smart Environmental Safety System

<img width="720" height="1019" alt="79e908e1-a92e-4ecf-a43f-8ea918420e05_thumb" src="https://github.com/user-attachments/assets/1297b5d8-62d6-479b-a410-e841fd8c5761" />

AirDrop is a custom-built, multi-node environmental safety system using sensors, IoT, custom PCBs and wearable alerts.

It keeps tabs on environmental changes, detects unusual patterns and sends alerts straight to a live dashboard + wearable.

## What it does

- Live env monitoring
- Airflow detection
- Motion + distance sensing
- Water detection
- GPS tracking
- Firebase realtime sync
- Live dashboard
- Wearable alerts
- Offline data logging
- Experimental risk scoring (0 to 100)

  <img width="719" height="528" alt="a0e548d1-ed86-4a3c-b847-40bb4d701651_thumb" src="https://github.com/user-attachments/assets/c1781e62-1f85-4f3d-b05c-5efbb6f950d4" />


## Hardware Setup

**Node 1 | Env Monitoring**
- ESP32
- BME680
- HC-SR04

**Node 2 | Motion Monitoring**
- ESP32
- MPU6050
- HC-SR04

**Extra Hardware**
- PMS5003
- DFRobot PAV3015
- Water-level sensors
- NEO-6M GPS
- DS3231 RTC
- MicroSD module

**Wearable**
- ESP32-C3 Super Mini
- 0.96-inch SSD1306 OLED
- 3.7V battery
- TP4056 charging module
- Vibration motor
- Active buzzer

<img width="718" height="382" alt="9281913b-9d55-400a-bcd8-220c13e674f0_thumb" src="https://github.com/user-attachments/assets/d29a9e80-da29-476a-b6f0-1ca97cbc902b" />

## System Flow

```text
Sensors → ESP32 Nodes → Wi-Fi
        → Firebase → Dashboard
        → Wearable Alerts
```

## Build It

1. **Parts:** Check `Airdrop_Verified_bom_usd.csv` for the full BOM, quantities and costs.
2. **Schematics:** Open the KiCad files and check footprints, power lines and GPIO connections.
3. **PCB:** Run ERC/DRC checks, then export Gerbers + drill files.
4. **Assembly:** Put the boards together and connect sensors using the schematics.
5. **Firmware:** Set up the ESP32 environment, libraries, GPIOs and Wi-Fi credentials.
6. **Firebase:** Create a project, enable Realtime Database and configure authentication.
7. **Dashboard:** Link Firebase and set up live sensor data, location info and alerts.
8. **Wearable:** Set up the ESP32-C3, OLED and notification components.
9. **Testing:** Test sensors, node communication, Firebase sync and dashboard alerts.

Use the actual schematics + datasheets for exact connections.

<img width="720" height="720" alt="7121b55e-af2c-41d3-9dc1-23b6806aa01f_thumb" src="https://github.com/user-attachments/assets/4f46e4b1-c4fa-4ddc-8fdd-8af04a79c035" />

## Risk Scoring

Experimental score: 0 to 100.

| Score | Level |
|---|---|
| 0 to 25 | Safe |
| 26 to 50 | Caution |
| 51 to 75 | Warning |
| 76 to 100 | Critical |

<img width="720" height="1313" alt="b83756e2-9042-49c7-8eec-910ac68286c1_thumb" src="https://github.com/user-attachments/assets/8ddcc7ba-9ae9-4b6c-964e-3955d1bf467a" />

## Repo Structure

```text
Airdrop/
├── Firmware/
├── Hardware/
├── Mechanical/
├── Refrences/
├── Airdrop_Verified_bom_usd.csv
└── README.md

```

## About

Made by **Samriddhi Gupta**.

Built around embedded systems, IoT, env monitoring, custom PCBs + wearable tech.
