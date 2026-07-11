# Managing Pump Schedules

The Grundfos ALPHA HWR features a built-in, 24/7 hardware schedule system. This allows the pump to turn on and off automatically without relying on a constant connection to Home Assistant.

This component provides full support for reading, writing, and enabling/disabling the schedule.

---

## 1. Enabling Schedule Support

To interact with schedules, you must use the schedule packages in your ESPHome configuration:

```yaml
packages:
  # The base pairing package (required for authentication)
  alpha_hwr: github://eman/esphome-alpha-hwr/packages/alpha_hwr_pairing.yaml@v0.9.0
  # Adds the schedule toggle switch, mode select, and JSON text sensor
  alpha_hwr_schedule: github://eman/esphome-alpha-hwr/packages/alpha_hwr_schedule.yaml@v0.9.0
  # Adds Home Assistant services for programmatic schedule writing
  alpha_hwr_schedule_editor: github://eman/esphome-alpha-hwr/packages/alpha_hwr_schedule_editor.yaml@v0.9.0
```

---

## 2. Reading the Schedule (JSON Format)

The `alpha_hwr_schedule` package provides a Text Sensor named "Weekly Schedule" that publishes the current schedule state as a compact JSON string. 

Because the pump supports 5 distinct schedule layers (0-4) with individual time blocks for each day, the JSON is minified to stay under Home Assistant's 255-character state limit.

### Example JSON State
```json
{"e":1,"s":{"0":[[360,480],0,0,0,0,0,0]}}
```

### Decoding the JSON
* `"e"`: The master enable flag. `1` means the schedule is active; `0` means it is disabled.
* `"s"`: The schedule layers dictionary. Keys are the layer indices (e.g., `"0"` for layer 0).
* The array inside a layer represents the 7 days of the week, starting with **Monday** at index 0.
* A value of `0` means no schedule is set for that day on this layer.
* An array like `[360, 480]` represents a time block in minutes from midnight. (360 = 06:00, 480 = 08:00).

So, the example above translates to: **Schedule is Enabled. On Layer 0, the pump runs on Monday from 06:00 to 08:00.**

---

## 3. Writing the Schedule via Home Assistant

The `alpha_hwr_schedule_editor` package creates native ESPHome services in Home Assistant that you can call from scripts or automations to edit the schedule.

*(Note: In Home Assistant, the service name is prefixed with your ESPHome node name, e.g., `esphome.my_pump_set_schedule_entry`)*

### Service: `set_schedule_entry`
Writes a time block to a specific layer and day.

**Service Data:**
* `data`: A string formatted as `"layer,day,start_hour,start_minute,end_hour,end_minute"`
  * `layer`: 0 to 4
  * `day`: 0 to 6 (0 = Monday, 6 = Sunday)

**Example:** Run the pump on Tuesday (Day 1) on Layer 0 from 07:15 to 09:30.
```yaml
action: esphome.my_pump_set_schedule_entry
data:
  data: "0,1,7,15,9,30"
```

### Service: `clear_schedule_entry`
Deletes a specific schedule entry.

**Service Data:**
* `data`: A string formatted as `"layer,day"`

**Example:** Clear the Tuesday schedule from Layer 0.
```yaml
action: esphome.my_pump_clear_schedule_entry
data:
  data: "0,1"
```

### Service: `set_schedule_enabled`
Toggles the global schedule master switch.

**Service Data:**
* `data`: `"1"` (Enable) or `"0"` (Disable)

### Service: `set_single_event`
The pump also supports one-time, date-specific events (e.g., run the pump on a specific holiday).

**Service Data:**
* `data`: A string formatted as `"begin_timestamp,end_timestamp"` (using Unix Epoch timestamps)

**Example:**
```yaml
action: esphome.my_pump_set_single_event
data:
  data: "1735718400,1735722000"
```

---

## 4. Advanced API (ESPHome Lambdas)

If you are writing custom C++ automations directly in ESPHome, you can bypass the string-based services and use the C++ API directly:

```cpp
// Create an entry for Monday, 06:00 to 08:00, Layer 0
esphome::alpha_hwr::ScheduleEntry entry(
  "Monday",  // day name
  6, 0,      // start hour, min
  8, 0,      // end hour, min
  0x02,      // action (0x02 = run pump)
  0,         // layer
  true       // enabled
);

// Write it non-blockingly
id(pump).set_schedule_entry(0, 0, entry, [](bool success) {
  ESP_LOGI("custom", "Schedule update: %s", success ? "OK" : "FAIL");
});
```
