# IoT-Enabled Autonomous Smart Energy Meter

**Application ID:** `VK26-IITH-SC-0318`  
**Competition:** Vishwakarma Awards 2026–27 (Maker Bhavan Foundation)  
**Theme:** Theme 6 — Sustainable Cities (*Smart Urban Infrastructure & Asset Tracking*)  
**Applicant:** Haniiska A — SRM Easwari Engineering College, Chennai  

---

## Codebase Overview

This repository contains the working embedded firmware and live Web Serial portal for the **Smart Energy Meter** prototype.

### Repository Files

```text
smart-energy-meter/
├── firmware/
│   └── smart_energy_meter_bgm220/
│       └── smart_energy_meter_bgm220.ino   # Silicon Labs BGM220 + INA219 + Relay firmware
├── index.html                              # TNEB Web Serial Consumer Portal & Billing Dashboard
├── .gitignore
└── README.md
```

### 1. Embedded Firmware (`firmware/smart_energy_meter_bgm220/smart_energy_meter_bgm220.ino`)
- **Board:** Silicon Labs BGM220 Explorer Kit (`BGM220-EK4314A`, ARM Cortex-M33).
- **Current Sensor:** Texas Instruments **INA219** (`0x40` over I2C via `Wire.h`), reading shunt voltage (`0.1 Ω` shunt, `15 mA` noise-floor cutoff).
- **Actuator:** 1-Channel 5V cutoff relay on `D1` (`PC0`), plus on-board LED (`LED_BUILTIN`) and manual toggle button (`BTN_BUILTIN`).
- **On-Chip Tariff Engine (`calculateTNEB()`):** Computes Tamil Nadu domestic **TNEB LT-1A** progressive slabs (`0–100` free, `101–200` `₹2.25/u`, `201–400` `₹4.50/u`, `401–500` `₹6.00/u`, `>500` `₹8.00/u`).
- **Serial Telemetry & Commands (`115200 baud`):** Emits live Voltage, Current, Active Power, Consumed Units (`kWh`), Estimated Bill, and Relay Status every 1 second; accepts `TRIP`/`OFF`/`0`/`CUT`, `ARM`/`ON`/`1`/`RESTORE`, and `RESET`/`CLEAR`/`ZERO`.

### 2. Web Serial Consumer Portal (`index.html`)
- Connects directly over USB using the browser **Web Serial API** (`115200 baud`, Google Chrome / Microsoft Edge).
- Displays live Voltage (`V`), Current (`A`), Power (`W`), Consumed Units (`kWh`), Power Factor, real-time Chart.js load graph, and TNEB slab breakdown.
- Supports dynamic **UPI QR** generation (`QRCode.js`), billing due-date state tracking, and 1-click remote relay **Trip / Restore** control.

---

## Hardware Pinout

| BGM220 Pin | Connected Module | Function |
| :--- | :--- | :--- |
| **`SDA / SCL` (I2C)** | TI INA219 (`0x40`) | Real-time physical shunt current sensing |
| **`D1` (`PC0 / MOSI`)** | 5V Relay `IN` | Active-low closed (`LOW` = Power ON, `HIGH` = Tripped) |
| **`PA4` (`LED_BUILTIN`)** | On-board LED0 | Relay armed status indicator |
| **`PC7` (`BTN_BUILTIN`)** | On-board BTN0 | Hardware toggle for relay trip / restore |
| **USB Serial (`115200`)** | PC Browser | Live telemetry & bidirectional commands |

---

## Quick Start

1. Open `firmware/smart_energy_meter_bgm220/smart_energy_meter_bgm220.ino` in Arduino IDE with Silicon Labs BGM220 board support installed and flash at `115200` baud.
2. Open `index.html` in Chrome or Edge, click **Connect USB**, and select the BGM220 serial port.
3. Monitor live load measurements, slab tariff calculation, and test **Trip Relay** / **Restore Power**.
