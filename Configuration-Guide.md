# Configuration Guide

This guide walks you through creating an ESPHome YAML configuration for your Grundfos ALPHA HWR. It starts with a minimal setup and builds up to advanced configurations using pre-built packages.

---

## 1. The Core Requirements

Before you can communicate with the pump, your ESP32 needs two fundamental components: a BLE Client (to talk to the pump) and a Time source (to synchronize the pump's internal clock).

```yaml
# 1. Define the BLE client with your pump's MAC address
ble_client:
  - mac_address: "XX:XX:XX:XX:XX:XX"
    id: hwr_pump_client

# 2. Configure a time source (SNTP or Home Assistant)
time:
  - platform: sntp
    id: sntp_time
    timezone: America/Los_Angeles
```

---

## 2. Minimal Configuration (Passive Telemetry)

If you only want to monitor the pump without pairing or bonding to it, you can configure the base telemetry. This gives you read-only access to standard operational metrics.

```yaml
alpha_hwr:
  id: pump
  ble_client_id: hwr_pump_client
  time_id: sntp_time
  
  # Basic Telemetry (No pairing required)
  flow:
    name: "Flow Rate"
  head:
    name: "Head Pressure"
  temp_media:
    name: "Water Temperature"
  rpm:
    name: "Motor Speed"
  power:
    name: "Power Consumption"
  ready_status:
    name: "Pump Ready"
```

---

## 3. Advanced Configuration (Pairing & Control)

To control the pump (change modes, set schedules) or read advanced diagnostic sensors (like AC/DC voltage and internal errors), the ESP32 needs a BLE bond with the pump.

This is done by setting `enable_pairing: true`. During the first connection, the ESP32 will negotiate a bond with the pump. This is ordinary BLE pairing — there is no application-level login or unlock step, despite what this page and the protocol notes used to say.

```yaml
alpha_hwr:
  id: pump
  ble_client_id: hwr_pump_client
  time_id: sntp_time
  enable_pairing: true # Required for control and advanced telemetry
  
  # Controls
  control_mode:
    name: "Control Mode"
  schedule:
    name: "Weekly Schedule"

  # Enhanced Telemetry
  voltage:
    name: "AC Voltage"
  current:
    name: "Motor Current"
  inlet_pressure:
    name: "Inlet Pressure"
```

### Advanced Component Settings

The component also provides tuning parameters to adjust its behavior. These are entirely optional but can be useful for debugging or highly specific setups:

* `reconnect_settle_time` (Time, default: `0s`): The delay after a disconnect before the ESP32 attempts to reconnect. If your pump takes a moment to boot up and prepare its encryption keys after a power cycle, setting this to a value like `5s` or `10s` can prevent BLE pairing failures caused by connecting too quickly.
* `control_state_poll_interval` (Time, default: `30s`): How often the component actively polls the pump to see if the control mode or state was changed out-of-band (e.g., by a user physically pressing buttons on the pump faceplate, or by the pump executing its internal schedule). Setting this to `0s` disables the polling.

---

## 4. The Recommended Approach: Using Packages

Instead of manually typing out every sensor in your YAML, the `esphome-alpha-hwr` project provides pre-built ESPHome packages. These packages contain optimized configurations and are the recommended way to use this component.

You can include them directly from GitHub in your YAML file.

### Option A: The Base Package
If you just want passive monitoring without pairing, use the base package:

```yaml
substitutions:
  mac_address: "AA:BB:CC:DD:EE:FF"

packages:
  alpha_hwr: github://eman/esphome-alpha-hwr/packages/alpha_hwr_base.yaml@v0.9.0
```

### Option B: The Pairing Package (Recommended)
If you want full control and all telemetry, use the pairing package. This automatically sets `enable_pairing: true` and defines every available sensor for you:

```yaml
substitutions:
  mac_address: "AA:BB:CC:DD:EE:FF"

packages:
  alpha_hwr: github://eman/esphome-alpha-hwr/packages/alpha_hwr_pairing.yaml@v0.9.0
```

Using packages ensures your configuration is always up-to-date and correctly formatted, preventing syntax errors and saving time.
