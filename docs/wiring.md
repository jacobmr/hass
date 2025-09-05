# Wiring Guide

## Components Needed
- ESP32-C3 development board
- MOSFET (e.g., IRLZ44N) or solid-state relay
- Power supply (matching your load requirements)
- Load (LED strip, light, etc.)
- Jumper wires
- Breadboard (optional)

## Connection Diagram

```
ESP32-C3 Board:
                     +-------------------+
                     |                   |
                     |              3.3V|--+
                     |              GND |  |
                     |             GPIO3|--+--->[Gate] MOSFET
                     |                   |  |
                     +-------------------+
                                        |
                                        |
MOSFET Connections:                     |
 +-------------+                        |
 |             |                        |
 |  [Gate]-----+ (Connect to GPIO3)     |
 |  [Drain]----+--->[Load]--->[Power +] |
 |  [Source]---+                        |
 |             |                        |
 +-------------+                        |
```

## Pinout

| ESP32-C3 Pin | Connection | Notes |
|--------------|------------|-------|
| 3.3V         | MOSFET Gate Resistor | 220Ω-1kΩ resistor recommended |
| GND          | MOSFET Source | Connect to common ground |
| GPIO3        | MOSFET Gate | PWM output for dimming |
| 5V/VIN       | Power Supply | 5V input for ESP32 |
| GND          | Power Supply Ground | Connect to power supply ground |

## Safety Notes
1. Ensure proper heat dissipation for the MOSFET if driving high currents
2. Use appropriate wire gauge for your load current
3. Double-check all connections before powering on
4. Consider adding a fuse for overcurrent protection in high-power applications

## Example with Common Components

For a 12V LED strip:
1. Connect ESP32-C3 to a 5V USB power supply
2. Connect MOSFET Source to GND
3. Connect MOSFET Drain to LED strip negative
4. Connect LED strip positive to 12V power supply
5. Connect 12V power supply ground to ESP32-C3 GND
