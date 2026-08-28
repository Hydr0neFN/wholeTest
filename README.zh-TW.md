[English](README.md) · **繁體中文**

# 反應遊戲 - 測試程式

在建構完整遊戲前，用於驗證所有硬體的簡化 3 裝置測試。

## 硬體設置

### 1. 顯示端 ESP32-S3 (800x480 Touch LCD)
- **MAC**: `D0:CF:13:01:D1:A4`
- **角色**：接收 ESP-NOW 封包，顯示 UI
- **接腳**：RGB 平行介面螢幕（自動設定）

### 2. 主機端 ESP32 (DevKit-C / ZY-ESP32)
- **MAC**: `88:57:21:B3:05:AC`
- **角色**：遊戲邏輯、音訊、NeoPixels、ESP-NOW 協調器
- **接腳**：
  - GPIO4: NeoPixel DIN (5 rings × 12 LEDs)
  - GPIO23: I2S DOUT (to MAX98357A)
  - GPIO26: I2S BCLK
  - GPIO25: I2S LRC

### 3. 搖桿端 ESP8266 (ESP-12F) × 2
- **搖桿 1 MAC**：`BC:FF:4D:F9:F3:91`
- **搖桿 2 MAC**：`BC:FF:4D:F9:AE:29`
- **角色**：按鈕輸入、反應計時
- **接腳**：
  - GPIO14: 按鈕 (active HIGH)

---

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

---

## 設置說明

### 1. 複製標頭檔
從 `/mnt/project/` 複製以下檔案至 `include/`：
- `Protocol.h`
- `GameTypes.h`
- `AudioDefs.h`
- `AudioManager.h`
- `display.h`
- `lgfx_conf.h`
- `ui.h`
- `ui_helpers.h`

### 2. 複製 UI 函式庫檔案
從 `/mnt/project/` 複製以下檔案至 `lib/ui/`：
- `ui.c`
- ~~`ui_MainScreen.c`~~ **請使用所提供的修正版 `ui_MainScreen.c`（取消了 player4 的註解 + SPIFFS 路徑）**
- `display.cpp`
- `lgfx_conf.cpp`
- `ui_helpers.c`

**重要事項**：修正後的 `ui_MainScreen.c` 檔案具有：
- 取消所有 4 位玩家的註解（先前 player4 已被停用）
- 取消所有 4 個 playerReady 圓圈的註解
- 使用 SPIFFS 路徑取代編譯後的點陣圖參照（`"S:/player1.png"` 格式）

### 3. 準備 SPIFFS 檔案

#### 顯示端圖片 (data/display/)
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

#### 主機端音訊 (data/host/)
1. 建立 4 個 MP3 檔案（建議單聲道、44.1kHz）：
   - `three.mp3` - "Three"
   - `two.mp3` - "Two"
   - `one.mp3` - "One"
   - `beep.mp3` - GO 嗶聲音效
2. 上傳至主機端 ESP32：
   ```bash
   pio run -e host_test -t uploadfs
   ```

### 4. 設定搖桿 ID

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

---

## 建置與上傳

### 選項 1：建置全部
```bash
pio run
```

### 選項 2：個別建置裝置
```bash
pio run -e display_test
pio run -e host_test
pio run -e joystick_test
```

### 上傳
```bash
pio run -e display_test -t upload    # Display
pio run -e host_test -t upload       # Host
pio run -e joystick_test -t upload   # Joystick
```

---

## 測試流程

### 1. 開機順序
1. **顯示端** - 應顯示帶有玩家圓圈的 "START" 畫面
2. **主機端** - 應印出 "Host ready!" 與配對裝置
3. **搖桿 1** - 應印出 "Joystick ready!" 並與主機配對
4. **搖桿 2** - 同上

### 2. 預期遊戲流程

**階段 1：IDLE（3 秒）**
- 主機端：NeoPixels 顯示彩虹動畫
- 顯示端：顯示 "START" 文字
- 音訊："Get ready" 語音

**階段 2：COUNTDOWN（3 秒）**
- 主機端：NeoPixels 紅燈閃爍
- 顯示端：顯示倒數數字（3、2、1）
- 音訊：語音倒數 "Three"、"Two"、"One"

**階段 3：GO SIGNAL**
- 主機端：NeoPixels 綠燈常亮
- 顯示端：出現 "GO!" 文字
- 音訊：嗶聲音效
- 搖桿端：開始計時

**階段 4：REACTION（等待按鈕按下）**
- 搖桿端：偵測按鈕按下，傳送反應時間
- 主機端：更新 NeoPixel 環（綠色=有效，紅色=懲罰）
- 顯示端：顯示反應時間

**階段 5：RESULTS（5 秒）**
- 序列埠：印出贏家
- 音訊：勝利號角音效
- 顯示端：顯示贏家與時間
- NeoPixels：贏家的燈環為綠色，輸家為紅色

**循環**：5 秒後返回 IDLE

### 3. 序列埠監視器輸出

**主機端（115200 鮑率）**：
```
=== HOST TEST (ESP32) ===
Audio system ready
Display paired
Joystick 1 paired
Joystick 2 paired
Host MAC: 88:57:21:B3:05:AC
Host ready!

IDLE - Press button to start
Countdown: 3
Countdown: 2
Countdown: 1
GO!
Player 1: 234 ms
Player 2: 456 ms

=== RESULTS ===
Player 1: 234 ms
Player 2: 456 ms
Player 1 WINS!
```

**搖桿端（115200 鮑率）**：
```
=== JOYSTICK TEST (ESP8266) ===
Host paired
Joystick ID: 0x01
My MAC: BC:FF:4D:F9:F3:91
Joystick ready!

Countdown: 3
Countdown: 2
Countdown: 1
GO! Waiting for button press...
Button pressed! Time: 234 ms
Sent CMD=0x26, DATA=234
```

---

## 疑難排解

### ESP-NOW 問題
- **"Host pair failed"**：檢查程式碼中的 MAC 位址是否與實際裝置的 MAC 相符
- **無通訊**：確認所有裝置都在同一個 Wi-Fi 頻道（6）
- **封包遺失**：縮短裝置間的距離（測試時 <10m）

### 顯示端問題
- **黑畫面**：檢查 LVGL 緩衝區配置（需要 PSRAM）
- **畫面錯亂**：驗證 `lgfx_conf.cpp` 中的 RGB 接腳對應
- **無 UI 元素**：確保 SPIFFS 圖片已正確上傳

### 音訊問題
- **無聲音**：檢查至 MAX98357A 的 I2S 接線
- **發出爆音/雜音**：確保 MP3 檔案為 44.1kHz 單聲道
- **找不到檔案**：驗證 SPIFFS 上傳是否成功

### NeoPixel 問題
- **燈不亮**：檢查 GPIO4 連接與 5V 電源
- **顏色錯誤**：在程式碼中調整 NEO_GRB 與 NEO_RGB 設定
- **閃爍**：在 5V 供電軌上加入 1000µF 電容器

---

## 後續步驟

此測試運作正常後：
1. 為搖桿加入 MPU-6050 晃動偵測
2. 實作完整遊戲狀態機（5 回合、計分）
3. 加入其餘音訊檔案（共 20+ 個）
4. 建立完整 UI 畫面（Join、Mode Select、Results、Winner）
5. 在顯示端加入觸控輸入處理
6. 實作 Protocol.h 中的所有顯示命令

---

## 檔案大小（估計值）

- **顯示端韌體**：~1.2 MB（LVGL + UI）
- **主機端韌體**：~1.0 MB（音訊 + ESP-NOW）
- **搖桿端韌體**：~300 KB（極簡）
- **顯示端 SPIFFS**：~100 KB（圖片）
- **主機端 SPIFFS**：~500 KB（音訊檔案）

---

## MAC 位址對照表

| 裝置 | MAC 位址 |
|------|----------|
| Host ESP32 | 88:57:21:B3:05:AC |
| Display ESP32-S3 | D0:CF:13:01:D1:A4 |
| Joystick 1 ESP8266 | BC:FF:4D:F9:F3:91 |
| Joystick 2 ESP8266 | BC:FF:4D:F9:AE:29 |

---

## 授權
教育專案 - Reaction Reimagined Game
