[回到 README](../README.zh-TW.md) · [English](troubleshooting.md)

# 疑難排解

## ESP-NOW 問題

- **"Host pair failed"**：檢查程式碼中的 MAC 位址是否與實際裝置的 MAC 相符
- **無通訊**：確認所有裝置都在同一個 Wi-Fi 頻道（6）
- **封包遺失**：縮短裝置間的距離（測試時 <10m）

## 顯示端問題

- **黑畫面**：檢查 LVGL 緩衝區配置（需要 PSRAM）
- **畫面錯亂**：驗證 `lgfx_conf.cpp` 中的 RGB 接腳對應
- **無 UI 元素**：確保 SPIFFS 圖片已正確上傳

## 音訊問題

- **無聲音**：檢查至 MAX98357A 的 I2S 接線
- **發出爆音/雜音**：確保 MP3 檔案為 44.1kHz 單聲道
- **找不到檔案**：驗證 SPIFFS 上傳是否成功

## NeoPixel 問題

- **燈不亮**：檢查 GPIO4 連接與 5V 電源
- **顏色錯誤**：在程式碼中調整 NEO_GRB 與 NEO_RGB 設定
- **閃爍**：在 5V 供電軌上加入 1000µF 電容器
