# Pump Modes Explained

The Grundfos ALPHA HWR is a variable-speed pump that offers 10 different control modes. These modes adjust the pump's performance based on the hydraulic conditions of your plumbing system or specific temperature targets.

When using the `alpha_hwr_schedule.yaml` or `alpha_hwr_controls.yaml` packages, a Select entity (`select.pump_control_mode`) is exposed to Home Assistant allowing you to switch between these modes instantly.

---

## The 10 Control Modes

### 1. Temperature Range (Recommended for DHW)
* **How it works:** The pump targets a specific return water temperature. It runs until the water returning to the pump reaches the `Temperature Range Max`, then turns off or slows down. When the water cools below the `Temperature Range Min`, it speeds up again.
* **When to use it:** This is the most efficient and recommended mode for standard hot water recirculation. It ensures the pipes are always warm while minimizing electricity and thermal heat loss from the pipes.

### 2. Constant Speed
* **How it works:** The pump acts like a traditional standard pump. It runs at a fixed speed (RPM) along a fixed performance curve, regardless of pressure or temperature.
* **When to use it:** Useful for troubleshooting, bleeding air from the system, or if you want to bypass all of the pump's internal smart logic and control the speed manually via Home Assistant automations.

### 3. Constant Pressure
* **How it works:** The pump maintains a constant differential pressure across the pump, regardless of the flow rate. If a valve opens (increasing flow), the pump speeds up to maintain the pressure.
* **When to use it:** Useful in systems with variable flow but where constant pressure at the fixtures/valves is required (e.g., underfloor heating with automatic valves).

### 4. Proportional Pressure
* **How it works:** Similar to Constant Pressure, but the target pressure decreases as the flow rate decreases. This compensates for friction losses in the pipes.
* **When to use it:** Best for relatively large systems with long pipe runs where friction loss is a major factor. 

### 5. Constant Flow
* **How it works:** The pump adjusts its speed to maintain a precise, constant flow rate (GPM/LPM) regardless of system resistance.
* **When to use it:** Useful in specialized applications where a specific volume of water must be moved over time.

### 6. DHW On/Off
* **How it works:** A simple binary mode designed for Hot Water Recirculation. When active, it runs the pump to circulate water; when disabled, it stops. 
* **When to use it:** When you are relying entirely on an external controller (like an ESPHome DHW demand detector) to make run/stop decisions.

### 7. Auto Adapt
* **How it works:** The pump continuously analyzes the plumbing system's resistance and usage patterns, automatically adjusting its performance curve to find the lowest possible energy consumption that still meets the system's needs.
* **When to use it:** The default "smart" mode for heating systems with unknown or changing hydraulic properties.

---

## Flow Limitation and Pipe Diameters

To prevent **flow-accelerated corrosion (FAC)** and noise in your plumbing system, the ALPHA HWR supports flow limitation. When setting up your system, particularly in *Constant Speed* or *Constant Flow* modes, you should be mindful of the maximum safe flow rates for your copper pipes:

| Pipe Diameter | Recommended Limit |
|---------------|-------------------|
| 1/2" (15mm)   | 1.5 GPM           |
| 3/4" (22mm)   | 2.3 GPM           |
| 1" (28mm)     | 3.8 GPM           |

---

## Setting the Mode via Home Assistant

Changing the dropdown in Home Assistant will immediately instruct the pump to switch modes. 

If you select a mode that requires a setpoint (like *Temperature Range* or *Constant Pressure*), ensure you also adjust the corresponding `number` entities (e.g., `Temperature Range Min` and `Temperature Range Max`) exposed by the component to set your target values.
