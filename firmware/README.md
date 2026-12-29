# ESP32 Firmware Overview

Firmware runs on the **ESP-WROOM-32** and manages continuous sensor fusion, fall detection, vital acquisition, and IoT alert dispatch.

## Pipeline Summary
- **Sampling & Sensor Fusion:** Polls `MPU-6050` acceleration/gyroscope vectors alongside `BMP280` relative altitude change to separate genuine falls from rapid sitting or normal wrist motion.
- **Physiological Telemetry:** Reads `MAX30102` infrared/red PPG channels over I2C to compute heart rate (BPM) and SpO2 (%) continuously.
- **Pre-Fall & Fall Logic:** Evaluates free-fall acceleration drops, impact magnitude spikes, orientation shifts, and post-impact inactivity windows.
- **False-Alarm Cancellation:** Triggers local buzzer + RGB alert; allows manual cancellation via the multi-function button (`ESP_IO27`) before escalating to caregiver IoT notifications within 10 seconds.
