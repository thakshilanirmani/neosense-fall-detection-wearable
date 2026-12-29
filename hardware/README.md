# Hardware & PCB Design

This directory holds schematic captures, PCB layout design files, and fabrication outputs for the **NeoSense** wearable unit.

- **Schematic Reference:** See [`docs/images/schematic.jpg`](../docs/images/schematic.jpg)
- **PCB 2D/3D & Fabricated Board:** See [`docs/images/pcb-design-to-fabrication.jpg`](../docs/images/pcb-design-to-fabrication.jpg)

## Core Hardware Subsystems
1. **Compute & Wireless:** `ESP-WROOM-32` dual-core MCU with onboard Wi-Fi/BLE.
2. **Sensing Bus (I2C):** `MPU-6050` 6-axis IMU, `BMP280` barometric pressure/altitude sensor, and `MAX30102` optical HR/SpO2 pulse oximeter.
3. **USB-UART & Auto-Reset:** `CH340G` USB-to-serial bridge (12 MHz crystal) with dual `BSS138` MOSFET auto-program circuitry and tactile `BOOT`/`RESET` switches.
4. **Power Management:** `TP4056` Li-Po charger module, `LP103450` 3.7 V 800 mAh Li-Po cell, `LM1117-3.3V` LDO regulator, and a `100 kΩ / 100 kΩ` voltage divider routed to `ESP_IO34` for battery level sensing.
5. **Local Feedback:** Piezo buzzer (`ESP_IO25`), RGB status LED (`ESP_IO26`, `ESP_IO14`, `ESP_IO12`), and multi-function user cancel/SOS button (`ESP_IO27`).
