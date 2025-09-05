# Home Assistant Integration Guide

This guide will help you integrate the HASS Dimmer with your Home Assistant installation.

## Prerequisites

- Home Assistant instance running (version 2023.1 or later recommended)
- ESP32-C3 device flashed with the HASS Dimmer firmware
- Both devices on the same local network

## Automatic Discovery (Recommended)

1. Ensure your Home Assistant and ESP32-C3 are on the same network
2. The device should appear automatically in Home Assistant's discovered devices
3. Go to **Settings** > **Devices & Services**
4. Look for a new device under "Discovered"
5. Click "Configure" and follow the on-screen instructions

## Manual Setup

If automatic discovery doesn't work, you can add the device manually:

1. In Home Assistant, go to **Settings** > **Devices & Services**
2. Click **+ ADD INTEGRATION** in the bottom right
3. Search for "ESPHome" and select it
4. Enter the device's IP address or hostname (default: `light-dimmer.local`)
5. Click **Submit**
6. If prompted, enter the encryption key:
   ```
   5Bt8rXvl5d/L0cs31CyndLgBMo+hemBCC3Qg6UX86jo=
   ```
7. Click **Finish**

## First-Time Setup

1. After adding the device, it will appear in your Home Assistant dashboard
2. The device will create a light entity named "Dimmable Light" by default
3. You can customize the entity name and icon in Home Assistant

## Using the Dimmer

### Basic Controls
- **Toggle**: Tap the light icon to turn on/off
- **Brightness**: Use the slider to adjust brightness
- **Color Temperature**: Not applicable (monochromatic light)

### Advanced Features

#### Scenes
Create lighting scenes in Home Assistant:
```yaml
# Example scene in configuration.yaml
scene:
  - name: Movie Night
    entities:
      light.dimmable_light:
        state: on
        brightness: 50
  - name: Reading
    entities:
      light.dimmable_light:
        state: on
        brightness: 100
```

#### Automations
Example automation to turn on the light at sunset:
```yaml
automation:
  - alias: "Turn on light at sunset"
    trigger:
      platform: sun
      event: sunset
    action:
      service: light.turn_on
      target:
        entity_id: light.dimmable_light
      data:
        brightness: 128
```

#### Groups
Group multiple lights together:
```yaml
group:
  living_room_lights:
    name: Living Room Lights
    entities:
      - light.dimmable_light
      - light.other_light
```

## Troubleshooting

### Device Not Found
1. Check that both devices are on the same network
2. Verify the ESP32-C3 is powered and connected to WiFi
3. Try accessing the device's web interface at `http://light-dimmer.local`

### Connection Issues
1. Check the logs in Home Assistant for error messages
2. Verify the encryption key matches
3. Try restarting both Home Assistant and the ESP32-C3

### Performance Issues
1. Ensure your WiFi signal is strong near the device
2. Reduce the update frequency in the configuration
3. Consider using a static IP for the device

## Advanced Configuration

### MQTT (Alternative to API)
If you prefer MQTT over the native API, add this to your configuration:

```yaml
# In your ESPHome config
mqtt:
  broker: "mqtt://homeassistant.local"
  username: "mqtt_user"
  password: "mqtt_password"
  discovery: true
```

### Customizing the Web Interface
Modify the web interface by editing the configuration:

```yaml
# Add to your configuration
esp32_camera:
  name: "Dimmer Camera"
  # Camera configuration here

web_server:
  port: 80
  auth:
    username: admin
    password: !secret web_password
```

## Security Considerations

1. Change the default OTA password
2. Use a strong WiFi password
3. Keep your Home Assistant installation updated
4. Consider setting up a separate IoT network

## Support

For additional help, please open an issue on our [GitHub repository](https://github.com/yourusername/hass-dimmer).
