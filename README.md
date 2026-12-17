# SENTINEL: Smart Lock & Security System

An **offline-first ESP32-S3 N16R8** access control system developed for the Fall 2026 **ICT-Enabled Mechatronic Systems** course at **Air University, Islamabad**.

**Live Showcase Website:** https://sentinel-netlify-site.netlify.app/

## Features
- **100% Offline Wi-Fi SoftAP:** Broadcasts `SENTINEL_WiFi` and hosts the web portal at `http://192.168.4.1` with zero internet dependency.
- **Dual Unlock Methods:** 4x4 matrix keypad PIN (`1234#`) and remote unlock from the mobile-first web dashboard.
- **Admin Override:** `9999#` clears active intrusion alarms and unlocks the latch.
- **Auto Re-Lock:** Non-blocking `millis()` timer automatically re-locks after `5.0 s ± 0.1 s`.
- **Configurable 3-Strike Intrusion Alarm:** Triggers after 3 consecutive wrong PIN attempts in **Physical** (flashing Red LED on GPIO 3), **Silent** (web banner, vibration & audio chime), or **Both** modes.
- **Live Event Log:** 25-entry circular RAM buffer synced to browser time via `/api/time`.
- **Built-In Purchase Portal:** Meezan Bank QR checkout and installation slot booking workflow.

## Hardware Pinout (ESP32-S3 Left Header)
| Component | ESP32-S3 Pin / Bus | Power Supply |
|---|---|---|
| 4x4 Matrix Keypad | Rows: GPIO 4–7 \| Cols: GPIO 10–13 | Passive (GPIO) |
| 0.96" SSD1306 OLED | SDA: GPIO 8 \| SCL: GPIO 9 | ESP32 `3V3` + GND |
| SG90 Micro Servo | Signal: GPIO 14 (50 Hz PWM) | LM2596 5.0 V Rail (Common GND) |
| Red LED (+ 220–330 Ω) | GPIO 3 | 3.3 V Logic |
| Green LED (+ 220–330 Ω) | GPIO 46 | 3.3 V Logic |
| LM2596 Buck Converter | IN+/IN− from DC Adapter | Calibrated 5.00 V ± 0.05 V |

**Total Final Build Cost:** PKR 3,000

## Team
- **Manal Fatima (2600848)** — Team Lead, Web Portal & Full Documentation Lead
- **Madiha Amer (2600809)** — Hardware Lead & System Assembler
- **Muhammad Hashim Khan (2600758)** — Firmware & Logic Integration

**Supervisor:** Sir Umer Farooq — Department of Mechatronics Engineering, Air University, Islamabad             [SENTINAL-CEA ICT Project-Complete Report.pdf](https://github.com/user-attachments/files/36514865/SENTINAL-CEA.ICT.Project-Complete.Report.pdf)
