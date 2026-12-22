[回到 README](../README.zh-TW.md) · [English](troubleshooting.md)

# 疑難排解

## ESP-NOW 問題

- **"Host pair failed"**：檢查程式碼中的 MAC 位址是否與實際裝置的 MAC 相符
- **無通訊**：確認所有裝置都在同一個 Wi-Fi 頻道（6）；`display_test.cpp` 沒有設定頻道
- **封包遺失**：縮短裝置間的距離（測試時 <10m）

## 顯示端問題

- **黑畫面**：確認兩個 LVGL 繪圖緩衝區有配置成功（`display.cpp` 從內部 DMA RAM 取得）。RGB 面板另外需要 PSRAM，而 `platformio.ini` 裡的 PSRAM 旗標是註解掉的
- **畫面錯亂**：檢查 `lgfx_conf.cpp` 中的 RGB 接腳對應
- **無 UI 元素**：圖片是編進韌體的，確認 `lib/ui/images` 有被編譯

## 音訊問題

- **無聲音**：檢查至 MAX98357A 的 I2S 接線
- **發出爆音/雜音**：確保 MP3 檔案為 44.1kHz 單聲道
- **找不到檔案**：確認 SPIFFS 上傳是否成功

## NeoPixel 問題

- **燈不亮**：檢查 GPIO4 連接與 5V 電源
- **顏色錯誤**：在程式碼中調整 NEO_GRB 與 NEO_RGB 設定
- **閃爍**：在 5V 供電軌上加入 1000µF 電容器
