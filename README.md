# Home Assistant - BMS Monitor (Ninebot G3 Max)

Monitor and automatically control charging for a Ninebot G3 Max
via its Xiaoxiang / JBD-BMS over Bluetooth Low Energy.

An ESP32 polls the BMS every 10 seconds and switches a relay in
series with the charger when the State of Charge falls below your
start threshold, and switches it off when it rises above your
stop threshold. Thresholds are adjustable in real time and applied immediately.
Relay and BLE connection on ESP32 board can be controlled in Home Assistant. 

## Features

- SOC, total voltage, current, power, capacity remaining and charging cycles
- All 17 individual cell voltages, min/max and delta voltage
- MOS / battery temperatures
- Charging, discharging, balancing and online status
- BMS error counts and status bitmasks
- Control charger and BLE connection ON/OFF on the ESP32 board in Home Assistant
- Real time adjustable Charge Start / Stop thresholds in Home Assistant
  - Defaults: Start at 40%, Stop at 80%
  - Thresholds are stored as globals and survive reboots
- Relay is forced OFF on boot / power loss
- OTA updates automatically suspend the BLE connection
- MQTT discovery via ESPHome

## Hardware

| Component | Details |
| :--- | :--- |
| Scooter | Ninebot G3 Max |
| BMS | Xiaoxiang / JBD-BMS (BLE) |
| Controller | ESP32 relay board with onboard SONGLE SLA-05VDC-SL-C 10A relay |
| Charger | Standard Ninebot / Segway G3 Max charger |

ESP32 Relay Board: <img width="968" height="733" alt="image" src="https://github.com/user-attachments/assets/4f289ec9-f018-4b46-89c4-a4cbd84ec793" />

Relay board product link: https://www.aliexpress.com/item/1005008498716615.html

See [docs/hardware.md](docs/hardware.md) and [docs/wiring.md](docs/wiring.md)
for wiring and safety information.

## How It Works

1. ESPHome connects via BLE to the BMS using `ble_client`.
2. The `syssi/esphome-jbd-bms` component polls the BMS every 10s.
3. On every `state_of_charge` update:
   - SOC < Start Threshold (e.g. 40%) and BMS charging is enabled -> Relay ON
   - SOC > Stop Threshold (e.g. 80%) and BMS charging is enabled -> Relay OFF
4. The hysteresis between the two thresholds prevents rapid relay switching.

## Installation

### 1. Find your BMS MAC address

Use a BLE scanner on your phone / laptop near the scooter and
note the MAC address of the JBD-BMS device.

### 2. ESPHome

Copy `esphome/charger.yaml` into your ESPHome config, create a
`secrets.yaml` next to it and fill in relevant user and passwords.
