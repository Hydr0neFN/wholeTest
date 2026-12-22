[Back to README](../README.md) · [繁體中文](hardware.zh-TW.md)

# Hardware setup

Three device types take part in the test. The programs hold each other's MAC addresses in their source (the host knows the other three boards, the display and joysticks know the host), so edit the addresses below to match your boards.

## 1. Display ESP32-S3 (800x480 Touch LCD)

- **MAC**: `D0:CF:13:01:D1:A4`
- **Role**: Receives ESP-NOW packets, shows UI
- **Pins**: RGB parallel display (auto-configured)

## 2. Host ESP32 (DevKit-C / ZY-ESP32)

- **MAC**: `88:57:21:B3:05:AC`
- **Role**: Game logic, audio, NeoPixels, ESP-NOW coordinator
- **Pins**:
  - GPIO4: NeoPixel DIN (5 rings × 12 LEDs)
  - GPIO25: I2S DOUT (to MAX98357A)
  - GPIO26: I2S BCLK
  - GPIO27: I2S LRC

## 3. Joystick ESP8266 (ESP-12F) × 2

- **MAC Joystick 1**: `BC:FF:4D:F9:F3:91`
- **MAC Joystick 2**: `BC:FF:4D:F9:AE:29`
- **Role**: Button input, reaction timing
- **Pins**:
  - GPIO14: Button (active LOW, internal pull-up)
  - GPIO4 / GPIO5 (SDA / SCL, MPU-6050) and GPIO12 (motor): on the board, not used by this test

## MAC address reference

| Device | MAC Address |
|--------|-------------|
| Host ESP32 | 88:57:21:B3:05:AC |
| Display ESP32-S3 | D0:CF:13:01:D1:A4 |
| Joystick 1 ESP8266 | BC:FF:4D:F9:F3:91 |
| Joystick 2 ESP8266 | BC:FF:4D:F9:AE:29 |
