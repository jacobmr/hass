# HASS Dimmer - ESP32-C3 PWM Dimmer for Home Assistant

This project provides firmware for an ESP32-C3 based PWM dimmer that can be controlled via Home Assistant. It's perfect for controlling LED strips, dimmable lights, or any other device that accepts PWM control.

## Features

- WiFi connectivity with Home Assistant integration
- Smooth dimming with adjustable frequency
- Web interface for easy control
- OTA (Over-The-Air) updates
- Fallback access point mode if WiFi connection fails
- Secure communication with encryption

## Hardware Requirements

- ESP32-C3 development board
- MOSFET or solid-state relay for PWM control
- Power supply matching your load requirements
- Wiring as per the schematic (see `docs/` folder)

## Installation

### Prerequisites

- [ESPHome](https://esphome.io/) installed on your system
- Home Assistant instance running

### Flashing the Firmware

1. Clone this repository:
   ```bash
   git clone https://github.com/yourusername/hass-dimmer.git
   cd hass-dimmer
   ```

2. Edit the `hass.yaml` file to set your WiFi credentials:
   ```yaml
   wifi:
     ssid: "YOUR_WIFI_SSID"
     password: "YOUR_WIFI_PASSWORD"
   ```

3. Connect your ESP32-C3 via USB and flash the firmware:
   ```bash
   esphome run hass.yaml
   ```

### Adding to Home Assistant

1. In Home Assistant, go to **Settings** > **Devices & Services**
2. Click **+ ADD INTEGRATION** and search for "ESPHome"
3. Enter the device's IP address or hostname (default: `light-dimmer.local`)
4. If prompted, enter the encryption key:
   ```
   5Bt8rXvl5d/L0cs31CyndLgBMo+hemBCC3Qg6UX86jo=
   ```
5. The device will appear as a light entity in Home Assistant

## Configuration

### PWM Settings

You can adjust the PWM frequency in the `hass.yaml` file:

```yaml
output:
  - platform: ledc
    pin: GPIO3
    id: gpio_03
    frequency: "1220Hz"  # Options: 1220Hz, 2441Hz, 4882Hz
```

### OTA Updates

To enable secure OTA updates, the following is pre-configured:
```yaml
ota:
  platform: esphome
  password: "fa12a4e581a7513099d8c5cbf19037e5"
```

## Troubleshooting

- **Device not found**: Ensure the device is properly powered and connected to your network
- **Connection issues**: Check your WiFi credentials and signal strength
- **Flashing problems**: Try holding the BOOT button while powering on the device to enter flash mode

## License

This project is open source and available under the MIT License.

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.
