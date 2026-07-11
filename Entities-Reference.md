# Entities Reference

The `alpha_hwr` component exposes internal telemetry and state data from the Grundfos GENI protocol. Below is a reference of every configuration variable available to define an entity in your YAML.

## Telemetry Sensors (Live Data)
These sensors stream live data from the pump. They update rapidly when the pump is running.

* `flow`: The water flow rate (in m³/h).
* `head`: The pump head pressure (in kPa).
* `power`: Real-time power consumption (in Watts).
* `rpm`: Motor speed (in RPM).
* `temp_media`: The temperature of the water inside the pump volute (in °C).
* `temp_pcb`: The temperature of the internal circuit board (in °C).
* `temp_control_box`: The ambient temperature inside the control box (in °C).
* `voltage`: The AC input voltage from the mains (in V).
* `voltage_dc`: The internal DC bus voltage (in V).
* `current`: Motor current draw (in A).
* `inlet_pressure`: Estimated inlet pressure (in bar).
* `head_rate`: The derivative of head pressure over time (kPa/s), used internally by the DHW detector.

## Diagnostic Sensors
These sensors report device metadata, lifetime statistics, and error states.

* `alarms`: A text string listing any currently active critical alarms (e.g., "51" for Blocked Motor).
* `warnings`: A text string listing any currently active non-critical warnings.
* `pairing_status`: A binary sensor indicating whether the ESP32 is currently bonded/paired with the pump.
* `ready_status`: A binary sensor indicating whether the pump is fully synchronized and ready to accept control commands.

### Alarm Code Reference
| Code | Error Type | Description |
|---|---|---|
| **4** | Overvoltage | Supply voltage is too high. |
| **29** | Forced Pumping | Water is being forced through the pump by another source. |
| **35** | Air in Media | Significant air bubbles detected in the system. |
| **40** | Undervoltage | Supply voltage is too low. |
| **43** | Impellers Forced | Impellers are being forced forward. |
| **51** | Blocked Motor | The rotor is jammed or blocked by debris. |
| **57** | Dry Running | The pump detects no water in the housing. |
| **72, 76, 85** | Internal Fault | Electronics or internal hardware failure. |
* `serial_number`: The pump's serial number.
* `software_version` / `hardware_version` / `ble_version`: Internal pump firmware versions.
* `product_name`: The human-readable name of the pump model.
* `product_version`: The pump's product version, decoded from the BLE advertisement before a connection is even established.
* `start_count`: Total number of times the pump has started in its lifetime.
* `operating_hours`: Total hours the pump has been running in its lifetime.
* `event_log`: A JSON string containing the pump's historical error log.
* `history`: A JSON string containing 7-day trend data stored by the pump.
* `cycle_timestamps`: A formatted text list of the timestamps for the pump's last 10 on/off cycles.
* `clock_diff`: The drift between the pump's internal clock and the ESP32's system time (in seconds).
* `last_clock_sync`: A timestamp string of the last successful SNTP synchronization.
* `pump_link_status`: BLE connection link status strings (e.g. indicating connection health).
* `pump_last_link_failure`: Reason for the last BLE disconnect.

## Controls & Setpoints (Provided via Packages)
When using the recommended `alpha_hwr_controls.yaml` package, the following interactive entities are exposed to Home Assistant, automatically bridging the raw component text sensors to native UI controls.

### Switches
* `Pump Enabled`: Controls whether the pump is allowed to operate in its configured mode. When disabled, the pump is explicitly stopped.
* `Schedule Enabled`: Toggles the pump's internal 24/7 weekly schedule.
* `Remote Mode`: Toggles whether the pump is controlled remotely (via BLE) or locally (via physical buttons).
* `Temperature AutoAdapt`: Enables/disables the AutoAdapt feature specifically when in Temperature Range mode.

### Selects
* `Pump Control Mode`: A dropdown to select between the supported modes (Constant Pressure, Proportional Pressure, Constant Speed, Temperature Control, Constant Flow, Cycle Time Control).

### Numbers (Setpoints)
These sliders dynamically show/hide based on the active `Pump Control Mode`.
* `Constant Pressure Setpoint`: Set target pressure in meters of water column (0.5 - 10.0 m).
* `Constant Speed Setpoint`: Set target motor speed in RPM (500 - 4500 RPM).
* `Constant Flow Setpoint`: Set target flow rate in m³/h (0.1 - 10.0 m³/h).
* `Temperature Range Min`: Set the minimum target temperature in °C.
* `Temperature Range Max`: Set the maximum target temperature in °C.
* `Proportional Pressure Setpoint`: Set target proportional pressure in meters.
* `Cycle Time ON`: Set the ON duration in minutes for DHW mode.
* `Cycle Time OFF`: Set the OFF duration in minutes for DHW mode.

### Buttons & Binary Sensors
* `Restart HWR Pump`: Reboots the ESP32 module.
* `Read Pump Clock`: Manually forces a read of the pump's internal RTC.
* `Pump Motor Active`: A read-only binary sensor indicating if the motor is physically spinning (RPM > 0).

### Raw Data Entities
* `schedule`: A JSON string representing the pump's internal 24/7 schedule. Writing to this state updates the hardware schedule.
* `single_events`: A text sensor for one-time calendar events (e.g., holidays).
