[回到 README](../README.zh-TW.md) · [English](hardware.md)

# 硬體設置

測試一共會用到三種裝置。host 的程式碼裡直接寫死了另外兩台的 MAC，所以下面列的位址要跟你手上的板子一致。

## 1. 顯示端 ESP32-S3 (800x480 Touch LCD)

- **MAC**: `D0:CF:13:01:D1:A4`
- **角色**：接收 ESP-NOW 封包，顯示 UI
- **接腳**：RGB 平行介面螢幕（自動設定）

## 2. 主機端 ESP32 (DevKit-C / ZY-ESP32)

- **MAC**: `88:57:21:B3:05:AC`
- **角色**：遊戲邏輯、音訊、NeoPixels、ESP-NOW 協調器
- **接腳**：
  - GPIO4: NeoPixel DIN (5 rings × 12 LEDs)
  - GPIO23: I2S DOUT (to MAX98357A)
  - GPIO26: I2S BCLK
  - GPIO25: I2S LRC

## 3. 搖桿端 ESP8266 (ESP-12F) × 2

- **搖桿 1 MAC**：`BC:FF:4D:F9:F3:91`
- **搖桿 2 MAC**：`BC:FF:4D:F9:AE:29`
- **角色**：按鈕輸入、反應計時
- **接腳**：
  - GPIO14: 按鈕 (active HIGH)

## MAC 位址對照表

| 裝置 | MAC 位址 |
|------|----------|
| Host ESP32 | 88:57:21:B3:05:AC |
| Display ESP32-S3 | D0:CF:13:01:D1:A4 |
| Joystick 1 ESP8266 | BC:FF:4D:F9:F3:91 |
| Joystick 2 ESP8266 | BC:FF:4D:F9:AE:29 |
