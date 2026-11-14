[Back to README](../README.md) · [繁體中文](setup.zh-TW.md)

# Setup

The project builds from the files in this repo plus a set of shared headers and UI files that you copy in by hand. Do the four steps below before the first build.

## Project structure

```
reaction-game-test/
├── platformio.ini           # PlatformIO config (3 environments)
├── include/                 # Shared header files
│   ├── Protocol.h           # ESP-NOW packet format
│   ├── GameTypes.h          # Game constants and enums
│   ├── AudioManager.h       # Audio playback (Host only)
│   ├── AudioDefs.h          # Sound file paths (Host only)
│   ├── display.h            # LVGL display driver (Display only)
│   ├── lgfx_conf.h          # LovyanGFX config (Display only)
│   ├── ui.h                 # SquareLine Studio UI (Display only)
│   └── ui_helpers.h         # LVGL helpers (Display only)
├── src/
│   ├── display_test.cpp     # Display program
│   ├── host_test.cpp        # Host program
│   └── joystick_test.cpp    # Joystick program
├── lib/                     # SquareLine Studio UI files
│   └── ui/
│       ├── ui.c
│       ├── ui_MainScreen.c
│       ├── display.cpp
│       ├── lgfx_conf.cpp
│       └── ui_helpers.c
└── data/                    # SPIFFS files
    ├── display/             # Images for display (~100KB total)
    │   ├── player1.png
    │   ├── player2.png
    │   ├── player3.png
    │   ├── player4.png
    │   ├── START.png
    │   ├── GO.png
    │   └── Ellipse_1.png (center circle)
    └── host/                # Audio files for host
        ├── three.mp3
        ├── two.mp3
        ├── one.mp3
        └── beep.mp3
```

`platformio.ini` sets `data_dir = data`, and `scripts/copy_data.py` runs as a pre-script. That script clears `data/` and copies files into it from `data_display` or `data_host` when those folders exist.

## 1. Copy header files

Copy these from `/mnt/project/` to `include/`:

- `Protocol.h`
- `GameTypes.h`
- `AudioDefs.h`
- `AudioManager.h`
- `display.h`
- `lgfx_conf.h`
- `ui.h`
- `ui_helpers.h`

## 2. Copy UI library files

Copy these from `/mnt/project/` to `lib/ui/`:

- `ui.c`
- ~~`ui_MainScreen.c`~~ **Use the corrected `ui_MainScreen.c` provided (has player4 uncommented + SPIFFS paths)**
- `display.cpp`
- `lgfx_conf.cpp`
- `ui_helpers.c`

**Important**: The corrected `ui_MainScreen.c` file has:

- All 4 players uncommented (previously player4 was disabled)
- All 4 playerReady circles uncommented
- SPIFFS paths instead of compiled bitmap references (`"S:/player1.png"` format)

## 3. Prepare SPIFFS files

### Display images (data/display/)

1. Copy these PNG files to `data/display/`:
   - `player1.png` - "PLAYER 1" red circle
   - `player2.png` - "PLAYER 2" red circle
   - `player3.png` - "PLAYER 3" red circle
   - `player4.png` - "PLAYER 4" red circle
   - `Pleayer_Ready_Circle.png` - Green circle overlay (shown when player ready)
   - `Big_GO_Circle.png` - Large green circle (background for GO/START)
   - `START.png` - "START" text
   - `GO.png` - "GO!" text
   - `Winner.png` - Winner screen graphic (optional for test)
2. Upload to Display ESP32-S3:
   ```bash
   pio run -e display_test -t uploadfs
   ```

### Host audio (data/host/)

1. Create 4 MP3 files (mono, 44.1kHz recommended):
   - `three.mp3` - "Three"
   - `two.mp3` - "Two"
   - `one.mp3` - "One"
   - `beep.mp3` - GO beep sound
2. Upload to Host ESP32:
   ```bash
   pio run -e host_test -t uploadfs
   ```

## 4. Configure joystick IDs

**For Joystick 1** (MAC: BC:FF:4D:F9:F3:91):

```cpp
// In joystick_test.cpp
#define MY_ID             ID_STICK1
```

**For Joystick 2** (MAC: BC:FF:4D:F9:AE:29):

```cpp
// In joystick_test.cpp
#define MY_ID             ID_STICK2
```

`platformio.ini` also has a `joystick2_test` environment that sets `-DMY_ID=ID_STICK2` in its build flags, while `joystick_test` sets `-DMY_ID=ID_STICK1`. Pick one way to choose the joystick and keep it consistent.
