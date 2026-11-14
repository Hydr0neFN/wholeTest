[回到 README](../README.zh-TW.md) · [English](setup.md)

# 設置說明

這個專案要能建置，除了 repo 裡的檔案，還需要手動複製一批共用標頭檔和 UI 檔案進來。第一次建置前，先把下面四步做完。

## 專案結構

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

`platformio.ini` 設了 `data_dir = data`，`scripts/copy_data.py` 會在建置前執行。這支腳本會清空 `data/`，如果 `data_display` 或 `data_host` 資料夾存在，就把裡面的檔案複製進去。

## 1. 複製標頭檔

從 `/mnt/project/` 複製以下檔案至 `include/`：

- `Protocol.h`
- `GameTypes.h`
- `AudioDefs.h`
- `AudioManager.h`
- `display.h`
- `lgfx_conf.h`
- `ui.h`
- `ui_helpers.h`

## 2. 複製 UI 函式庫檔案

從 `/mnt/project/` 複製以下檔案至 `lib/ui/`：

- `ui.c`
- ~~`ui_MainScreen.c`~~ **請用附的修正版 `ui_MainScreen.c`（取消了 player4 的註解 + SPIFFS 路徑）**
- `display.cpp`
- `lgfx_conf.cpp`
- `ui_helpers.c`

**重要事項**：修正版的 `ui_MainScreen.c` 做了這幾件事：

- 取消所有 4 位玩家的註解（先前 player4 已被停用）
- 取消所有 4 個 playerReady 圓圈的註解
- 改用 SPIFFS 路徑，不再參照編譯進去的點陣圖（`"S:/player1.png"` 格式）

## 3. 準備 SPIFFS 檔案

### 顯示端圖片 (data/display/)

1. 複製以下 PNG 檔案至 `data/display/`：
   - `player1.png` - "PLAYER 1" 紅色圓圈
   - `player2.png` - "PLAYER 2" 紅色圓圈
   - `player3.png` - "PLAYER 3" 紅色圓圈
   - `player4.png` - "PLAYER 4" 紅色圓圈
   - `Pleayer_Ready_Circle.png` - 綠色圓圈覆蓋層（玩家準備就緒時顯示）
   - `Big_GO_Circle.png` - 綠色大圓圈（GO/START 的背景）
   - `START.png` - "START" 文字
   - `GO.png` - "GO!" 文字
   - `Winner.png` - 贏家畫面圖形（測試時為選用）
2. 上傳至顯示端 ESP32-S3：
   ```bash
   pio run -e display_test -t uploadfs
   ```

### 主機端音訊 (data/host/)

1. 建立 4 個 MP3 檔案（建議單聲道、44.1kHz）：
   - `three.mp3` - "Three"
   - `two.mp3` - "Two"
   - `one.mp3` - "One"
   - `beep.mp3` - GO 嗶聲音效
2. 上傳至主機端 ESP32：
   ```bash
   pio run -e host_test -t uploadfs
   ```

## 4. 設定搖桿 ID

**搖桿 1**（MAC：BC:FF:4D:F9:F3:91）：

```cpp
// In joystick_test.cpp
#define MY_ID             ID_STICK1
```

**搖桿 2**（MAC：BC:FF:4D:F9:AE:29）：

```cpp
// In joystick_test.cpp
#define MY_ID             ID_STICK2
```

`platformio.ini` 另外有一個 `joystick2_test` environment，build flags 裡帶 `-DMY_ID=ID_STICK2`；`joystick_test` 則帶 `-DMY_ID=ID_STICK1`。兩種選法挑一種用，不要混著改。
