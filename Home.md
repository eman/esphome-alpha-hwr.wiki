# Grundfos ALPHA HWR ESPHome Component

Welcome to the official documentation for the **Grundfos ALPHA HWR ESPHome component**. This custom component integrates your Grundfos ALPHA HWR hot water recirculation pump into Home Assistant via ESPHome using Bluetooth Low Energy (BLE).

## Wiki Navigation

* **[Configuration Guide](Configuration-Guide.md)** - *(How-to Guide)* Walk through creating your ESPHome configuration, from minimal telemetry to full authentication using packages.
* **[Pump Modes Explained](Pump-Modes.md)** - *(Explanation)* Understand the hydrodynamics of the different operating modes and choose the right one for your home.
* **[Entities Reference](Entities-Reference.md)** - *(Reference)* A complete dictionary of every sensor, text sensor, and control exposed by this component.
* **[Managing Schedules](Schedules.md)** - *(How-to Guide)* Learn how to interact with and program the pump's built-in 24/7 hardware scheduler.
* **[Automation Examples](Automations.md)** - *(How-to Guide)* Copy-paste ESPHome and Home Assistant automations for smart presence, geofencing, and DHW demand tracking.

---

## Hardware Prerequisites

* An ESP32 board with Bluetooth capabilities (e.g., ESP32-C3, ESP32-S3).
* The Grundfos ALPHA HWR pump within Bluetooth range of your ESP32 node.
