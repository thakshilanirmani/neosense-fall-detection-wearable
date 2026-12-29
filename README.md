<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="docs/assets/banner-light.svg">
  <img alt="NeoSense Wearable Fall Detection Banner" src="docs/assets/banner-light.svg">
</picture>

<p align="left">
  <img src="https://img.shields.io/badge/MCU-ESP32-1E3A8A?style=flat-square" alt="ESP32"/>
  <img src="https://img.shields.io/badge/Sensors-MPU6050%20%7C%20BMP280%20%7C%20MAX30102-0EA5E9?style=flat-square" alt="Sensors"/>
  <img src="https://img.shields.io/badge/Hardware-Custom%20PCB%20%2B%203D%20Enclosure-334155?style=flat-square" alt="Custom PCB"/>
  <img src="https://img.shields.io/badge/Alert%20Latency-%3C10s-475569?style=flat-square" alt="Latency"/>
  <img src="https://img.shields.io/badge/License-MIT-64748B?style=flat-square" alt="MIT License"/>
</p>

**NeoSense** is a wrist-worn biomedical assistive device engineered for elderly safety—combining custom ESP32 hardware, multi-sensor fusion (IMU + barometer + HR/SpO2), real-time fall detection & pre-fall prediction, and sub-10-second caregiver IoT alerts with 24+ hour battery autonomy.

---

## Key Specifications

| Metric / Subsystem | Specification |
| :--- | :--- |
| **Microcontroller** | `ESP-WROOM-32` (Dual-Core 240 MHz, Wi-Fi / BLE) |
| **Motion & Altitude Sensors** | `MPU-6050` (6-Axis IMU) + `BMP280` (Barometric Altitude) |
| **Physiological Sensor** | `MAX30102` (Optical Heart Rate & SpO2 over I2C) |
| **Power & Battery Life** | `3.7 V 800 mAh` Li-Po (`TP4056` + `LM1117-3.3V`) — **24+ hours** |
| **Emergency Alert Latency** | **< 10 seconds** to companion web interface & mobile IoT alert |
| **Enclosure** | Custom ergonomic SolidWorks CAD, 3D-printed PLA with wrist strap |

---

## System Architecture

```mermaid
flowchart LR
    subgraph SENSING["Wrist Sensor Suite (I2C)"]
        IMU["MPU-6050<br/>6-Axis IMU"]
        BARO["BMP280<br/>Barometer"]
        PPG["MAX30102<br/>HR / SpO2"]
    end

    subgraph CORE["Custom PCB (ESP-WROOM-32)"]
        MCU["Sensor Fusion &<br/>Fall Prediction"]
        PWR["TP4056 + LM1117-3.3V<br/>3.7V Li-Po + ADC Monitor"]
        LOCAL["Buzzer, RGB LED &<br/>Cancel/SOS Button"]
    end

    subgraph CLOUD["Companion IoT Platform"]
        WEB["Web Dashboard<br/>Continuous Vitals"]
        ALERT["Caregiver Alert<br/>(<10s Notification)"]
    end

    IMU --> MCU
    BARO --> MCU
    PPG --> MCU
    PWR --> MCU
    MCU --> LOCAL
    MCU -- "Wi-Fi Telemetry" --> WEB
    MCU -- "Emergency Trigger" --> ALERT
```

---

## Engineering Highlights

- **End-to-End Hardware Design:** Executed full circuit schematic capture, 2-layer custom PCB layout (`CH340G` USB-UART, `BSS138` auto-reset, `ESP-WROOM-32`, sensor headers, and power management), fabrication, soldering, and bring-up testing.
- **Multi-Modal Fall Detection:** Fused 6-axis inertial data (`MPU-6050`) with barometric height shifts (`BMP280`) and physiological telemetry (`MAX30102`) to detect falls and predict pre-fall instability while suppressing false alarms.
- **Ergonomic 3D Packaging:** Modeled a compact snap-fit enclosure in SolidWorks separating the Li-Po battery bay, custom purple PCB, and skin-contact optical sensor aperture.
- **Continuous Caregiver Visibility:** Paired local audible/visual alerts (with user cancel button) with a companion web dashboard and mobile emergency alerting delivering notifications within 10 seconds.

---

## Hardware & Prototype Gallery

### Full System Schematic
![NeoSense Full Schematic](docs/images/schematic.jpg)

### PCB Design to Fabricated Hardware
![PCB Layout, 3D Render, and Fabricated Board](docs/images/pcb-design-to-fabrication.jpg)

### Assembled Custom PCB & Power-On Bring-Up
| Top Assembly | Bottom Assembly (USB-UART & Power) |
| :---: | :---: |
| ![Assembled PCB Top](docs/images/pcb-top-assembled.jpg) | ![Assembled PCB Bottom](docs/images/pcb-bottom-assembled.jpg) |

| Powered Hardware Test | Internal Enclosure Packaging |
| :---: | :---: |
| ![Hardware Power-On Test](docs/images/hardware-power-on-test.jpg) | ![Internal Assembly](docs/images/enclosure-internal-assembly.jpg) |

### SolidWorks Enclosure & Wearable Prototype
![SolidWorks CAD and 3D-Printed Enclosure](docs/images/enclosure-cad-and-3d-print.jpg)

| Early Perfboard Prototype (OLED + MAX30102) | Wrist-Worn Wearable Demo |
| :---: | :---: |
| ![Perfboard Prototype](docs/images/breadboard-prototype-oled-max30102.jpg) | ![Wearable Wrist Demo](docs/images/wearable-wrist-demo.jpg) |

---

## Repository Structure

```text
neosense-fall-detection-wearable/
├── hardware/          # Schematic documentation & PCB subsystem breakdown
├── firmware/          # Sensor fusion, fall detection & IoT telemetry notes
├── cad/               # SolidWorks enclosure design overview
├── docs/
│   ├── assets/        # Light/Dark adaptive SVG headers
│   └── images/        # Schematics, PCB fabrication, CAD & prototype photos
├── .gitignore
└── LICENSE
```

---

## License

Released under the [MIT License](LICENSE).
