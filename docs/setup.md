[Back to README](../README.md) · [繁體中文](setup.zh-TW.md)

# Setup

Everything needed to build is in the repo: headers in `include/`, the UI in `lib/ui/`, the audio files in `data_host/`.

## Project structure

```
platformio.ini        # 4 environments: display_test, host_test, joystick_test, joystick2_test
partitions.csv        # partition table for the display build
include/              # Protocol.h, GameTypes.h, AudioManager.h, AudioDefs.h, display / UI headers
lib/ui/               # SquareLine Studio UI, images compiled in as C arrays
src/                  # display_test.cpp, host_test.cpp, joystick_test.cpp
data_host/            # MP3 files for the host
scripts/copy_data.py  # pre-build: refills data/ from data_host/
```

An earlier version of this setup had you copy the headers and UI files in by hand and upload PNG images to the display's SPIFFS. Neither is needed any more.

## Host audio

`data_dir` is `data/`. Before a `host_test` build, `scripts/copy_data.py` deletes that folder and copies `data_host/` into it. Then:

```bash
pio run -e host_test -t uploadfs
```

The test plays `ready.mp3`, `three.mp3`, `two.mp3`, `one.mp3`, `beep.mp3` and `victory.mp3`.

## Joystick IDs

The environment sets the ID: `joystick_test` builds with `-DMY_ID=ID_STICK1`, `joystick2_test` with `-DMY_ID=ID_STICK2`. No edit in the source is needed.

## Display UI

The screen was generated with SquareLine Studio 1.5.4 for LVGL 8.3.11. It holds all 4 player circles; an earlier export had player 4 disabled.
