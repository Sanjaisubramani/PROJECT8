# 🔥 IOT-BASED-FIRE-SAFETY-SYSTEM

> An IoT-enabled industrial safety system for firecracker manufacturing units integrating real-time fire detection, X–Y axis flame localization, automated servo-controlled water suppression, toxic gas monitoring, and remote emergency dispatch using STM32F103, ESP32, GSM SIM800L, and ThingSpeak IoT.

---

## 📋 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [System Architecture](#system-architecture)
- [Hardware Components](#hardware-components)
- [Software Tools](#software-tools)
- [Circuit & Pin Connections](#circuit--pin-connections)
- [How It Works](#how-it-works)
- [Fire Localization Logic](#fire-localization-logic)
- [Communication Protocols](#communication-protocols)
- [Results](#results)
- [Future Scope](#future-scope)

---

## Overview

Firecracker manufacturing industries are among the most hazardous industrial environments due to the presence of highly flammable and explosive materials. Even a small spark, gas leakage, or temperature rise can trigger catastrophic accidents. Conventional fire safety systems such as standalone alarms, manual extinguishers, and undirected sprinklers depend heavily on human intervention and lack real-time automated response.

This project addresses that gap with an **IoT-Enabled Intelligent Safety and Hazard Monitoring System** that integrates multi-sensor monitoring, X–Y axis flame localization, servo-controlled directional water suppression, cloud data logging, and GSM-based emergency alerts — **all without any manual intervention**.

---

## Features

- ✅ 8 × KY-026 flame sensors in X–Y axis configuration for fire localization
- ✅ DHT11 temperature sensor — triggers alert above 40–50°C
- ✅ MQ-9 gas sensor — detects CO, CH₄, LPG, and other flammable gases
- ✅ Servo motor-based directional water spray (180° horizontal + 180° vertical)
- ✅ Relay-controlled water pump for automated fire suppression
- ✅ LED + buzzer local alert indicators for on-site workers
- ✅ GSM SIM800L — sends SMS and voice call alerts to authorities
- ✅ ESP32 IoT bridge — pushes real-time data to ThingSpeak cloud dashboard
- ✅ Works without internet (GSM fallback for emergency alerts)
- ✅ Powered by regulated 12V DC supply with LM2596 buck converter
- ✅ Published research paper — IJSDR Vol. 11, Issue 4, April 2026

---

## System Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│  INPUT UNIT                                                     │
│                                                                 │
│  FLAME SENSING LAYER    8 × KY-026 Flame Sensors (X–Y Grid)     │
│  TEMPERATURE LAYER      DHT11 Temperature & Humidity Sensor     │
│  GAS SENSING LAYER      MQ-9 Gas Sensor (CO, CH₄, LPG)          │
└──────────────────────────────┬──────────────────────────────────┘
                               │ GPIO / ADC
┌──────────────────────────────▼──────────────────────────────────┐
│  PROCESSING UNIT        STM32F103C6T6 Microcontroller           │
│                         (ARM Cortex-M3, HAL Library)            │
└──────────────────────────────┬──────────────────────────────────┘
               ┌───────────────┼───────────────┐
               │               │               │
┌──────────────▼───┐ ┌─────────▼──────┐ ┌─────▼──────────────────┐
│  OUTPUT UNIT     │ │  IoT UNIT      │ │  COMM UNIT             │
│                  │ │                │ │                        │
│  2 × MG946 Servo │ │  ESP32 Module  │ │  GSM SIM800L           │
│  Relay + Pump    │ │  ThingSpeak    │ │  SMS + Voice Call      │
│  LED + Buzzer    │ │  Cloud         │ │  Emergency Contacts    │
└──────────────────┘ └────────────────┘ └────────────────────────┘
```

### Block Diagram

```
8 × Flame Sensors ──┐
DHT11 Temp Sensor ──► STM32F103 MCU ──► 2 × Servo Motors ──► Directional Spray
MQ-9 Gas Sensor ────┘       │        └► Relay + Water Pump ──► Fire Suppression
                            │        └► LED + Buzzer ──────────► Local Alert
                            │
                     ESP32 (UART) ──► ThingSpeak Cloud ──► Remote Dashboard
                            │
                     GSM SIM800L ──► SMS + Call ──────────► Authorities
                            │
                    +12V → LM2596 Buck Converter → Regulated 5V / 3.3V
```

---

## Hardware Components

| Component | Model | Interface | Purpose |
|---|---|---|---|
| Main Microcontroller | STM32F103C6T6 | — | Central processing unit (ARM Cortex-M3) |
| IoT Microcontroller | ESP32 | UART | Wi-Fi bridge to ThingSpeak cloud |
| Flame Sensor (×8) | KY-026 | GPIO / ADC | X–Y axis fire detection & localization |
| Temperature Sensor | DHT11 | Single-Wire | Temperature & humidity monitoring |
| Gas Sensor | MQ-9 | ADC (Analog) | CO, CH₄, LPG detection |
| Servo Motor (×2) | MG946 | PWM | Directional water spray control |
| GSM Module | SIM800L | UART | SMS + voice call emergency alerts |
| Water Pump | Mini DC Pump | GPIO (Relay) | Fire suppression water supply |
| Relay Module | 5V Relay | GPIO | Water pump switching |
| LED Indicator | Standard LED | GPIO | Visual local alert |
| Buzzer | Piezoelectric | GPIO | Audible local alert |
| Voltage Regulator | LM2596 Buck Converter | — | 12V → 5V / 3.3V regulation |

---

## Software Tools

| Tool | Purpose |
|---|---|
| **STM32 CubeMX** | Graphical peripheral configuration & HAL code generation |
| **STM32 CubeIDE** | Firmware development, compilation, and debugging |
| **STM32 CubeProgrammer** | Flashing compiled firmware via ST-LINK V2 |
| **Arduino IDE** | ESP32 firmware for ThingSpeak IoT communication |
| **ThingSpeak** | Cloud IoT dashboard for real-time data logging and visualization |

### Libraries Used

| Library | Platform | Purpose |
|---|---|---|
| `STM32 HAL` | STM32 CubeIDE | Hardware abstraction for GPIO, ADC, UART, TIM, PWM |
| `WiFi.h` | Arduino IDE (ESP32) | Wi-Fi connectivity for cloud data upload |
| `ThingSpeak` | Arduino IDE (ESP32) | Push sensor data to ThingSpeak cloud |

### HAL Functions Used

| HAL Function | Purpose |
|---|---|
| `HAL_GPIO_ReadPin()` | Read flame sensor digital signals |
| `HAL_ADC_GetValue()` | Read MQ-9 gas sensor analog values |
| `HAL_TIM_PWM_Start()` | Generate PWM signals for MG946 servo motors |
| `HAL_UART_Transmit()` | Send data to ESP32 and GSM SIM800L |

---

## Circuit & Pin Connections

### KY-026 Flame Sensors (×8) → STM32F103

| Sensor Pin | STM32 Pin | Description |
|---|---|---|
| VCC | 3.3V – 5V | Power |
| GND | GND | Ground |
| D0 | GPIO (Digital Input) | Fire detection signal |
| A0 | ADC Pin | Analog flame intensity |

### DHT11 Temperature Sensor → STM32F103

| DHT11 Pin | STM32 Pin | Description |
|---|---|---|
| VCC | 3.3V – 5V | Power |
| DATA | GPIO | Single-wire digital communication |
| GND | GND | Ground |

### MQ-9 Gas Sensor → STM32F103

| MQ-9 Pin | STM32 Pin | Description |
|---|---|---|
| VCC | 5V | Power |
| GND | GND | Ground |
| A0 | ADC Pin | Analog gas concentration output |
| D0 | GPIO | Digital threshold output |

### MG946 Servo Motors (×2) → STM32F103

| Servo Pin | STM32 Pin | Description |
|---|---|---|
| VCC | 5V – 6V | Power |
| GND | GND | Ground |
| SIGNAL | PWM Timer Output | Position control (50 Hz PWM) |

> Base servo: horizontal 180° rotation | Upper servo: vertical 180° rotation

### GSM SIM800L → STM32F103 (UART)

| SIM800L Pin | STM32 Pin | Description |
|---|---|---|
| VCC | 4V (stable supply) | Power (2A peak current required) |
| GND | GND | Ground |
| TXD | UART RX | GSM data to STM32 |
| RXD | UART TX | AT commands from STM32 |

### ESP32 → STM32F103 (UART)

| ESP32 Pin | STM32 Pin | Description |
|---|---|---|
| GPIO16 (RX) | UART TX | Receive sensor data from STM32 |
| GPIO17 (TX) | UART RX | Send acknowledgment to STM32 |
| GND | GND | Common ground |

### 5V Relay Module → STM32F103

| Relay Pin | STM32 Pin | Description |
|---|---|---|
| VCC | 5V | Power |
| GND | GND | Ground |
| IN | GPIO Output | Relay trigger signal |
| COM / NO | Water Pump | Pump switching terminals |

### LED & Buzzer → STM32F103

| Component Pin | STM32 Pin | Description |
|---|---|---|
| LED Anode | GPIO (PC13) | Visual alert output |
| Buzzer (+) | GPIO (PB12) | Audible alert output |
| GND | GND | Ground (via resistor for LED) |

### LM2596 Buck Converter → Power Rail

| Connection | Description |
|---|---|
| IN+ | +12V DC power supply positive |
| IN− | 12V supply ground |
| OUT+ | Regulated 5V output to system components |
| OUT− | Regulated ground reference |

---

## How It Works

1. **Boot** — STM32F103 initializes all peripherals (GPIO, ADC, UART, TIM/PWM).
2. **Continuous Monitoring** — 8 flame sensors, DHT11, and MQ-9 continuously stream data to STM32 via GPIO and ADC.
3. **Threshold Check** — STM32 compares readings against predefined safety limits:
   - Flame sensor triggered → fire detected
   - Temperature > 40–50°C → elevated risk
   - Gas concentration > safe threshold → toxic/flammable gas alert
4. **Fire Localization** — The X–Y arrangement of 8 flame sensors identifies the approximate fire zone within the facility.
5. **Servo Targeting** — STM32 calculates servo angles based on the detected flame position and rotates both MG946 motors via PWM to aim the water nozzle precisely at the fire source.
6. **Suppression** — Relay activates the water pump; water is directed through the tube attached to the servo bracket toward the fire location.
7. **Local Alert** — LED blinks and buzzer sounds to warn workers on-site.
8. **GSM Alert** — STM32 sends AT commands to SIM800L, which dispatches SMS and voice calls to factory managers, supervisors, and fire services.
9. **Cloud Upload** — STM32 sends sensor data over UART to ESP32, which publishes it to ThingSpeak for remote real-time monitoring.

---

## Fire Localization Logic

The system uses **8 KY-026 flame sensors arranged in an X–Y grid** across the factory floor, enabling directional fire identification and targeted suppression.

```
Sensors Initialize
        │
        ▼
Continuous Monitoring Loop
        │
        ├─► Read 8 × Flame Sensors (GPIO)
        ├─► Read DHT11 Temperature (Single-Wire)
        └─► Read MQ-9 Gas Sensor (ADC)
        │
        ▼
Any Sensor Exceeds Threshold?
        │
       YES
        │
        ▼
Identify Fire Zone (X–Y Position from Sensor Index)
        │
        ▼
Calculate Servo Angles
angle = (flame_pos × 180.0) / 8.0
        │
        ▼
Rotate Base Servo (Horizontal) + Upper Servo (Vertical)
        │
        ▼
Activate Relay → Water Pump ON
        │
        ├─► Trigger LED + Buzzer (Local Alert)
        ├─► Send AT Commands → GSM SIM800L → SMS + Call
        └─► Send Data via UART → ESP32 → ThingSpeak Cloud
```

**PWM Servo Control:**
- 1 ms pulse width → ~0° rotation
- 1.5 ms pulse width → ~90° rotation
- 2 ms pulse width → ~180° rotation
- Frequency: 50 Hz

---

## Communication Protocols

### UART (ESP32 & GSM)
- Asynchronous serial communication at **115200 bps**
- STM32 sends formatted sensor data to ESP32 over UART
- ESP32 parses data string (`Flame:x Temperature:y`) and uploads to ThingSpeak

**Example AT commands (GSM):**
```
AT                              // Check module
AT+CMGF=1                       // Set SMS text mode
AT+CMGS="+91XXXXXXXXXX"         // Set recipient number
> ALERT! FIRE DETECTED!         // Message body + Ctrl+Z to send
```

### PWM (Servo Motors)
- Timer-generated PWM via STM32 HAL (`HAL_TIM_PWM_Start`)
- 50 Hz frequency with variable duty cycle for angular positioning
- `TIM_CHANNEL_1` → Base servo (horizontal) | `TIM_CHANNEL_2` → Upper servo (vertical)

### Single-Wire (DHT11)
- DHT11 transmits 40-bit packets (temperature + humidity + checksum)
- Read via STM32 GPIO with timing-based protocol

### ADC (MQ-9 Gas Sensor)
- Analog output read via `HAL_ADC_Start` + `HAL_ADC_GetValue`
- 12-bit resolution, compared against `SMOKE_LEVEL 750` threshold

### Electromagnetic Relay (Water Pump)
- STM32 GPIO pin drives relay IN signal
- Relay COM–NO contacts switch pump power circuit ON/OFF

---

## Results

The system was successfully tested on hardware under real-time conditions. Key outcomes:

- Flame sensors correctly identified fire presence and approximate location in the X–Y zone.
- Servo motors accurately rotated to the calculated angle and directed water precisely toward the fire source.
- Water pump activated automatically through relay within milliseconds of detection.
- MQ-9 gas sensor detected simulated gas leakage and triggered local alerts.
- DHT11 temperature threshold correctly identified elevated temperature conditions.
- GSM SIM800L successfully sent SMS alerts and made voice calls to emergency contacts.
- ThingSpeak cloud dashboard received and displayed live flame, temperature, and gas data.
- LED and buzzer provided immediate on-site warnings to personnel.
- LM2596 buck converter maintained stable regulated power to all components.
- Research paper published in IJSDR Vol. 11, Issue 4, April 2026 (Impact Factor: 9.15).

---

## Future Scope

- **AI/ML hazard prediction** — Train models on historical sensor data to detect fire risk patterns before ignition
- **Thermal imaging** — Integrate camera module for visual fire monitoring using image processing
- **Wireless sensor nodes** — Deploy LoRa / ZigBee based distributed sensor network across large factory floors
- **Robotic suppression** — Motorized water cannon units for stronger, mobile fire control
- **Mobile app** — Real-time dashboard for supervisors with instant push notifications
- **Renewable power** — Solar + battery backup for operation during power outages
- **Expanded IoT** — Migrate to Firebase or AWS IoT for scalable fleet monitoring
- **Multi-industry scaling** — Adapt system for chemical plants, oil refineries, and warehouses

---

> *Built to protect lives and infrastructure in India's high-risk firecracker manufacturing sector through intelligent embedded systems and IoT.*
