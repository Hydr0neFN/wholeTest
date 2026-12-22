[回到 README](../README.zh-TW.md) · [English](setup.md)

# 設置說明

建置需要的東西都在 repo 裡：標頭檔在 `include/`，UI 在 `lib/ui/`，音檔在 `data_host/`。

## 專案結構

```
platformio.ini        # 4 environments: display_test, host_test, joystick_test, joystick2_test
partitions.csv        # partition table for the display build
include/              # Protocol.h, GameTypes.h, AudioManager.h, AudioDefs.h, display / UI headers
lib/ui/               # SquareLine Studio UI, images compiled in as C arrays
src/                  # display_test.cpp, host_test.cpp, joystick_test.cpp
data_host/            # MP3 files for the host
scripts/copy_data.py  # pre-build: refills data/ from data_host/
```

舊版的步驟要手動複製標頭檔和 UI 檔，還要把 PNG 圖片上傳到顯示器的 SPIFFS。現在兩件事都不用做了。

## 主機音檔

`data_dir` 是 `data/`。建置 `host_test` 之前，`scripts/copy_data.py` 會刪掉這個資料夾，再把 `data_host/` 複製進去。接著執行：

```bash
pio run -e host_test -t uploadfs
```

這個測試會播 `ready.mp3`、`three.mp3`、`two.mp3`、`one.mp3`、`beep.mp3` 和 `victory.mp3`。

## 搖桿 ID

ID 由 environment 決定：`joystick_test` 帶 `-DMY_ID=ID_STICK1`，`joystick2_test` 帶 `-DMY_ID=ID_STICK2`，不用改程式碼。

## 顯示器 UI

畫面是用 SquareLine Studio 1.5.4（LVGL 8.3.11）產生的，4 個玩家圓圈都在；早先匯出的版本停用了第 4 位玩家。
