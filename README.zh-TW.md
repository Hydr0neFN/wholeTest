[English](README.md) · **繁體中文**

# wholeTest

寫 [Reaction Time Duel](https://github.com/Hydr0neFN/ReactionTimeDuel) 之前跑的硬體檢查：一顆 ESP32 能不能同時推五個 LED 燈環和喇叭、用 ESP-NOW 連上觸控螢幕和兩支搖桿，再量出按鈕反應時間。三支小程式、兩位玩家，反覆玩同一種反應回合。已封存，完整的遊戲在另一個 repo。

## 一回合

```mermaid
sequenceDiagram
    participant D as 顯示器（ESP32-S3）
    participant H as 主機（ESP32）
    participant J as 兩支搖桿（ESP8266）
    H->>D: IDLE、3、2、1、GO（廣播）
    H->>J: 同一個廣播
    Note over J: 收到 GO 開始計時
    J->>H: 反應時間（ms）
    Note over H: 序列埠印出贏家，5 秒後重來
```

主機先待機 3 秒，每秒倒數一次，共三次，然後發 GO。中間沒有隨機延遲，節奏背得起來。GO 的時候按鈕已經按著就算犯規，10 秒內沒按也算犯規。

## 看得到什麼

- LED 燈環：待機彩虹，倒數時紅燈閃，GO 變綠。
- 喇叭（經 I2S 擴大機）：「ready」、「three、two、one」、嗶聲，有贏家時放號角聲。
- 反應時間和贏家：印在主機的序列埠，115200 baud。

目前程式的已知缺口：

- `display_test.cpp` 沒有設定 Wi-Fi 頻道，另外兩支都固定在 channel 6。照現在的程式，顯示器應該收不到任何封包，要自己補上那一行。
- 就算收得到，顯示器也只有「START」、「GO」和玩家圓圈，拿不到反應時間。
- 主機會把玩家的燈環設成紅或綠，但 GO 的動畫馬上又蓋過去。

## 接線

| 板子 | 腳位 | 接到 |
|---|---|---|
| 主機 | GPIO4 | NeoPixel 資料線（5 個 12 顆燈環） |
| 主機 | GPIO25 / 26 / 27 | I2S DOUT / BCLK / LRC（MAX98357A） |
| 搖桿 | GPIO14 | 按鈕接地（用內建上拉） |

顯示器是 7 吋 800x480 的 ESP32-S3 觸控開發板，平行 RGB 面板。三支程式用寫死的 MAC 位址互相找，要換成自己板子的；見[硬體](docs/hardware.zh-TW.md)。

## 建置

用 PlatformIO。

```bash
pio run -e display_test -t upload
pio run -e host_test -t upload
pio run -e host_test -t uploadfs        # the MP3 files, from data_host/
pio run -e joystick_test -t upload      # joystick 1
pio run -e joystick2_test -t upload     # joystick 2
```

UI 圖片直接編進顯示器韌體，不用另外上傳檔案。

## 其他文件

- [設置說明](docs/setup.zh-TW.md)：專案結構、檔案、搖桿 ID。
- [測試流程](docs/testing.zh-TW.md)：上電順序和序列埠輸出。
- [疑難排解](docs/troubleshooting.zh-TW.md)。

## 授權

MIT License，見 [LICENSE](LICENSE)。教學用專案 Reaction Reimagined Game。
