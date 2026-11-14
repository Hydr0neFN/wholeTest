[回到 README](../README.zh-TW.md) · [English](testing.md)

# 測試流程

三支程式都燒進去，每塊板子開一個序列埠監視器（115200 鮑率），再照下面的順序上電。

## 1. 開機順序

1. **顯示端** - 應顯示 "START" 畫面，上面有玩家圓圈
2. **主機端** - 應印出 "Host ready!" 與配對裝置
3. **搖桿 1** - 應印出 "Joystick ready!" 並與主機配對
4. **搖桿 2** - 同上

## 2. 預期遊戲流程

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

## 3. 序列埠監視器輸出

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
