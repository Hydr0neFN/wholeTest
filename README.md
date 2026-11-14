**English** · [繁體中文](README.zh-TW.md)

# Reaction Game - Test Programs

A simplified 3-device test that validates all the hardware before the full game is built: one host ESP32, one display ESP32-S3 and two joystick ESP8266 boards.

## At a glance

| | |
|---|---|
| Problem | The full game needs ESP-NOW links, audio, NeoPixels and an 800x480 touch display, so each part had to be checked on real boards first. |
| What I built | Three small firmware programs in one PlatformIO project: a host that runs the game states, a display that draws the UI, and two joysticks that time a button press and send the result back. |
| Result | The sample serial log shows the display and both joysticks paired, then reaction times of 234 ms and 456 ms. |
| Stack | PlatformIO, Arduino framework, ESP-NOW, LVGL, LovyanGFX, Adafruit NeoPixel, ESP8266Audio |
| Status | archived |

## How it works

```
                   ESP-NOW, WiFi channel 6
   +----------------+            +-------------------+
   |  Host ESP32    |<---------->|  Display ESP32-S3 |
   |  game states   |            |  800x480 UI       |
   +-------+--------+            +-------------------+
           |
      +----+----+
      |         |
+-----------+ +-----------+
| Stick 1   | | Stick 2   |
| ESP8266   | | ESP8266   |
+-----------+ +-----------+
```

The host owns the state machine and the timing. It sends the state to the display and to both joysticks over ESP-NOW, and it drives the NeoPixel rings and the audio. A joystick starts its timer on the GO signal and sends its reaction time back. The display reads its images from SPIFFS. The host reads its MP3 files from SPIFFS and plays them through a MAX98357A.

## What broke and how it was fixed

The generated `ui_MainScreen.c` had player 4 disabled, so the UI did not show the fourth player. The corrected file has all 4 players and all 4 playerReady circles uncommented. It also uses SPIFFS paths in the `"S:/player1.png"` format instead of compiled bitmap references.

The shared headers and the UI library files start outside this repo. Copy them from `/mnt/project/` into `include/` and `lib/ui/` before the first build. See [docs/setup.md](docs/setup.md).

The test uses two joysticks, so the host tracks Player 1 and Player 2 only. A valid press turns that player's ring green; a penalty turns it red. The sample run reports 234 ms and 456 ms.

## Build / run

Build all, or one device at a time:

```bash
pio run
```

```bash
pio run -e display_test
pio run -e host_test
pio run -e joystick_test
```

Upload:

```bash
pio run -e display_test -t upload    # Display
pio run -e host_test -t upload       # Host
pio run -e joystick_test -t upload   # Joystick
```

Approximate sizes: display firmware ~1.2 MB (LVGL + UI), host firmware ~1.0 MB (Audio + ESP-NOW), joystick firmware ~300 KB (minimal), display SPIFFS ~100 KB (images), host SPIFFS ~500 KB (audio files).

## Repo layout

| Path | Contents |
|---|---|
| `platformio.ini` | PlatformIO config (3 environments) and build flags |
| `partitions.csv` | Partition table for the display build |
| `include/` | Shared headers: protocol, game types, audio, display, UI |
| `lib/ui/` | SquareLine Studio UI files |
| `src/` | `display_test.cpp`, `host_test.cpp`, `joystick_test.cpp` |
| `scripts/` | `copy_data.py`, the pre-build script that fills `data/` |
| `test/` | PlatformIO unit test folder (stub) |

Pins, roles and MAC addresses: [docs/hardware.md](docs/hardware.md). Copy steps and SPIFFS files: [docs/setup.md](docs/setup.md). Power-on order, game flow and serial output: [docs/testing.md](docs/testing.md). Common failures: [docs/troubleshooting.md](docs/troubleshooting.md).

## Limits and open items

- The test runs 2 joysticks, not the 4 players of the full game.
- Add MPU-6050 shake detection to the joysticks.
- Implement the full game state machine (5 rounds, scoring).
- Add the remaining audio files (20+ total).
- Create the full UI screens (Join, Mode Select, Results, Winner).
- Add touch input handling on the display.
- Implement all display commands from `Protocol.h`.

## License

There is no LICENSE file in this repo. The project is labelled: Educational project - Reaction Reimagined Game.
