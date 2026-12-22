[Back to README](../README.md) · [繁體中文](troubleshooting.zh-TW.md)

# Troubleshooting

## ESP-NOW issues

- **"Host pair failed"**: Check MAC addresses in code match actual device MACs
- **No communication**: Verify all devices on same WiFi channel (6); `display_test.cpp` does not set it
- **Packet loss**: Reduce distance between devices (<10m for testing)

## Display issues

- **Black screen**: Check that the two LVGL draw buffers allocate (`display.cpp` takes them from internal DMA RAM). The RGB panel also needs PSRAM, and the PSRAM flags in `platformio.ini` are commented out
- **Garbled graphics**: Verify RGB pin mapping in `lgfx_conf.cpp`
- **No UI elements**: The images are compiled into the firmware; check that `lib/ui/images` is built

## Audio issues

- **No sound**: Check I2S wiring to MAX98357A
- **Crackling**: Ensure MP3 files are 44.1kHz mono
- **File not found**: Verify SPIFFS upload succeeded

## NeoPixel issues

- **No lights**: Check GPIO4 connection and 5V power
- **Wrong colors**: Adjust NEO_GRB vs NEO_RGB in code
- **Flickering**: Add 1000µF capacitor on 5V rail
