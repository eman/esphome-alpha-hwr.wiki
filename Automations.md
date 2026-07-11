# Automations & Cookbooks

Connecting your Grundfos ALPHA HWR to Home Assistant allows you to control your hot water recirculation based on actual occupancy and usage patterns, rather than relying solely on time-based schedules.

Here are a few common automation examples to help you get started.

## Example 1: Presence-Based Boost (Motion Sensors)

Why rely on a schedule when you can turn the pump on exactly when someone enters the bathroom? This automation turns the pump on when motion is detected, ensuring hot water is waiting for them by the time they reach the sink.

```yaml
alias: "DHW: Bathroom Motion Boost"
mode: restart
trigger:
  - platform: state
    entity_id: binary_sensor.bathroom_motion
    to: "on"
condition:
  - condition: state
    entity_id: select.hwr_pump_control_mode
    # Only run if the pump is currently Off or Auto.
    # Don't interrupt if it's already running.
    state: "Off" 
action:
  # Turn on Temperature Control mode
  - service: select.select_option
    target:
      entity_id: select.hwr_pump_control_mode
    data:
      option: "Temperature Control"
  
  # Wait for 5 minutes, or until the water reaches target temp (optional)
  - delay: "00:05:00"
  
  # Turn the pump back off
  - service: select.select_option
    target:
      entity_id: select.hwr_pump_control_mode
    data:
      option: "Off"
```

## Example 2: Geofencing (Away Mode)

There is no reason to circulate hot water if nobody is home. This automation ensures the pump is turned off when the house is empty, saving electricity and gas.

```yaml
alias: "DHW: Disable Pump When Away"
trigger:
  - platform: state
    entity_id: zone.home
    to: "0" # Everyone has left
action:
  - service: select.select_option
    target:
      entity_id: select.hwr_pump_control_mode
    data:
      option: "Off"
```

You can pair this with a return automation that re-enables your preferred mode when someone arrives back home.

---

## Advanced: Using the DHW Demand Detector

The `esphome-alpha-hwr` project includes an advanced, custom ESPHome component called the `dhw_demand` detector. 

**Important Concept:** The DHW demand detector is *not* used to trigger the pump to turn on. 

When a user opens a tap (creating a "DHW Demand"), mains water pressure pushes hot water from the tank straight to the fixture. The pump is not needed for this flow. Instead, the DHW demand detector analyzes hydraulic transients (pressure drops, power spikes) to determine if water is flowing because of *actual usage* vs. *closed-loop recirculation*.

### Example 3: Tracking Real Water Usage

You can use the `dhw_demand` binary sensor to accurately track shower or sink usage durations, even while the pump is running its standard recirculation cycles.

```yaml
alias: "DHW: Log Shower Duration"
trigger:
  - platform: state
    entity_id: binary_sensor.dhw_demand
    to: "off"
    from: "on"
condition:
  # Only log if the demand lasted longer than 3 minutes (likely a shower)
  - condition: template
    value_template: >
      {{ (as_timestamp(now()) - as_timestamp(trigger.from_state.last_changed)) > 180 }}
action:
  - service: logbook.log
    data:
      name: "Hot Water System"
      message: >
        A shower/draw just completed. 
        It lasted {{ ((as_timestamp(now()) - as_timestamp(trigger.from_state.last_changed)) / 60) | round(1) }} minutes.
```

### Example 4: Suspend Recirculation During Active Draws

If someone is already showering, the mains pressure is aggressively pushing hot water through the pipes. Running the recirculation pump during this time is a waste of electricity and can actually create turbulence in the pipes.

You can use the `dhw_demand` sensor to temporarily pause the pump.

```yaml
alias: "DHW: Suspend Pump During Active Draw"
mode: restart
trigger:
  - platform: state
    entity_id: binary_sensor.dhw_demand
    to: "on"
action:
  # Turn off the pump
  - service: select.select_option
    target:
      entity_id: select.hwr_pump_control_mode
    data:
      option: "Off"
      
  # Wait for the demand to end
  - wait_for_trigger:
      - platform: state
        entity_id: binary_sensor.dhw_demand
        to: "off"
        
  # Resume normal Temperature Control mode
  - service: select.select_option
    target:
      entity_id: select.hwr_pump_control_mode
    data:
      option: "Temperature Control"
```
