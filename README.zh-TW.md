[English](README.md) · **繁體中文**

# 反應遊戲 - 測試程式

在開始做完整遊戲之前，先用三台裝置把所有硬體驗過一遍：一台 host ESP32、一台 display ESP32-S3，再加兩支 ESP8266 搖桿。

## 一眼看過

| | |
|---|---|
| 問題 | 完整遊戲需要 ESP-NOW 連線、音訊、NeoPixels 和 800x480 觸控螢幕都正常，所以先做這個測試逐項確認。 |
| 做了什麼 | 同一個 PlatformIO 專案裡的三支小韌體：host 跑遊戲狀態，display 畫 UI，兩支搖桿量按鍵反應時間再送回 host。 |
| 結果 | 範例序列埠輸出顯示 display 和兩支搖桿都配對成功，回報的反應時間是 234 ms 和 456 ms。 |
| 技術 | PlatformIO、Arduino framework、ESP-NOW、LVGL、LovyanGFX、Adafruit NeoPixel、ESP8266Audio |
| 狀態 | archived |

## 運作方式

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

host 負責狀態機和計時。它把目前狀態用 ESP-NOW 送給 display 和兩支搖桿，同時控制 NeoPixel 燈環和音效。搖桿收到 GO 訊號就開始計時，按下按鍵再把反應時間送回 host。display 的圖片從 SPIFFS 讀，host 的 MP3 也放在 SPIFFS，經 MAX98357A 播出來。

## 遇到的問題與修正

SquareLine 產生的 `ui_MainScreen.c` 把 player 4 停用了，第四位玩家不會出現在畫面上。修正版把 4 位玩家和 4 個 playerReady 圓圈全部取消註解，圖片也改成 SPIFFS 路徑，格式像 `"S:/player1.png"`，不再用編譯進去的點陣圖。

共用的標頭檔和 UI 函式庫檔案不在這個 repo 裡。第一次建置前，要從 `/mnt/project/` 複製到 `include/` 和 `lib/ui/`，步驟寫在 [docs/setup.md](docs/setup.md)。

這個測試只接兩支搖桿，所以 host 只追蹤 Player 1 和 Player 2。有效按下會讓該玩家的燈環變綠，懲罰則是變紅。範例那次跑出 234 ms 和 456 ms。

## 建置與執行

要全部建置，或一次只建一台：

```bash
pio run
```

```bash
pio run -e display_test
pio run -e host_test
pio run -e joystick_test
```

上傳：

```bash
pio run -e display_test -t upload    # Display
pio run -e host_test -t upload       # Host
pio run -e joystick_test -t upload   # Joystick
```

大致大小：display 韌體 ~1.2 MB（LVGL + UI）、host 韌體 ~1.0 MB（音訊 + ESP-NOW）、搖桿韌體 ~300 KB（極簡）、display SPIFFS ~100 KB（圖片）、host SPIFFS ~500 KB（音訊檔）。

## 專案結構

| 路徑 | 內容 |
|---|---|
| `platformio.ini` | PlatformIO 設定（3 個 environment）與 build flags |
| `partitions.csv` | display 建置用的分區表 |
| `include/` | 共用標頭檔：protocol、遊戲型別、音訊、display、UI |
| `lib/ui/` | SquareLine Studio 產生的 UI 檔 |
| `src/` | `display_test.cpp`、`host_test.cpp`、`joystick_test.cpp` |
| `scripts/` | `copy_data.py`，建置前填 `data/` 的腳本 |
| `test/` | PlatformIO 單元測試資料夾（空殼） |

接腳、角色和 MAC 位址看 [docs/hardware.md](docs/hardware.md)。複製步驟和 SPIFFS 檔案看 [docs/setup.md](docs/setup.md)。開機順序、遊戲流程和序列埠輸出看 [docs/testing.md](docs/testing.md)。常見問題看 [docs/troubleshooting.md](docs/troubleshooting.md)。

## 限制與待辦

- 測試只用 2 支搖桿，完整遊戲才有 4 位玩家。
- 搖桿要加 MPU-6050 晃動偵測。
- 實作完整遊戲狀態機（5 回合、計分）。
- 補齊其餘音訊檔（共 20+ 個）。
- 做完整 UI 畫面（Join、Mode Select、Results、Winner）。
- display 加上觸控輸入處理。
- 實作 `Protocol.h` 裡所有 display 指令。

## 授權

MIT License，詳見 [LICENSE](LICENSE)。專案性質標為：Educational project - Reaction Reimagined Game。
