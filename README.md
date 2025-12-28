# WearableOS Capstone Project

**Edge AI Enabled Body-Worn Device for Real-Time Glucose Monitoring**

## Overview

A product-grade wearable glucose monitoring prototype built on ZephyrOS RTOS with Bluetooth Low Energy communication.

### Key Features
- ✅ Multi-threaded RTOS architecture (5 concurrent threads)
- ✅ Event-driven IPC pipeline using Zephyr message queues
- ✅ Custom BLE GATT service with 128-bit UUID
- ✅ Mock NIR sensor with signal preprocessing
- ✅ Edge AI inference simulation (hardware-ready)
- ✅ Power-aware design for battery operation
- ✅ Privacy-preserving (on-device only, no cloud)

## Target Platform

- **OS:** ZephyrOS v4.x
- **Board:** nRF52840 DK (nrf52840dk/nrf52840)
- **Language:** C
- **Build System:** west + CMake + Ninja
- **Wireless:** Bluetooth Low Energy (BLE)

## System Architecture

```
SensorThread (HIGH)
    ↓ [k_msgq] raw_reading
PreprocessThread (MEDIUM)
    ↓ [k_msgq] filtered_feature
EdgeAIThread (MEDIUM)
    ↓ [k_msgq] glucose_mg/dL
BLEThread (LOW)
    ↓ [BLE notify]
Mobile App
```

PowerManagerThread monitors system idle state and demonstrates battery-conscious design.

## Build Instructions

### Prerequisites
- Zephyr SDK installed
- west tool configured
- ARM GCC toolchain

### Build
```bash
cd glucose_wearable
west build -b nrf52840dk/nrf52840 .
```

### Flash (with hardware)
```bash
west flash
```

### Memory Footprint
- **Flash:** ~123 KB (11.77% of 1MB)
- **RAM:** ~30 KB (11.54% of 256KB)

## Project Structure

```
glucose_wearable/
├── src/
│   └── main.c          # All thread implementations + BLE GATT
├── prj.conf            # Zephyr Kconfig settings
├── CMakeLists.txt      # Build configuration
├── details.txt         # Project specification
└── README.md           # This file
```

## Thread Architecture

| Thread | Priority | Frequency | Responsibility |
|--------|----------|-----------|----------------|
| **SensorThread** | HIGH | 1 Hz | Mock NIR sensor readings |
| **PreprocessThread** | MEDIUM | Event-driven | Signal filtering & normalization |
| **EdgeAIThread** | MEDIUM | Event-driven | Glucose inference (mock ML) |
| **BLEThread** | LOW | Event-driven | BLE GATT notifications |
| **PowerManagerThread** | LOWEST | 0.2 Hz | Power state monitoring |

## BLE Service

- **Service UUID:** `fa:ce:00:10:91:11:e7:a2:63:4e:32:9e:4b:6a:01:23`
- **Characteristic UUID:** `fa:ce:00:20:6e:7f:0a:a7:1f:42:5c:2b:6f:93:34:a3`
- **Characteristic:** Glucose (uint16, mg/dL)
- **Properties:** Read + Notify
- **Device Name:** `GlucoseWearable`

## Development Phases

- [x] **Phase 1:** RTOS skeleton with 5 threads
- [x] **Phase 2:** IPC data pipeline (message queues)
- [x] **Phase 3:** BLE GATT service integration
- [x] **Phase 4:** Power management & optimization
- [x] **Phase 5:** Documentation & demo readiness

## License

Academic and Educational Use Only

---

**Final-Year Capstone Project | Embedded Systems | RTOS | BLE | Edge AI**
