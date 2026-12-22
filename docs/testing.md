[Back to README](../README.md) · [繁體中文](testing.zh-TW.md)

# Testing procedure

Flash all three programs, open a serial monitor on each board at 115200 baud, and power the boards in the order below.

## 1. Power on sequence

1. **Display** - Should show "START" with the player circles (the "GO" image is also visible until the first IDLE arrives)
2. **Host** - Should print "Host ready!" with paired devices
3. **Joystick 1** - Should print "Joystick ready!" and pair with host
4. **Joystick 2** - Same as above

## 2. Expected game flow

The display lines below assume that it is on channel 6; `display_test.cpp` does not set the channel itself.

**Phase 1: IDLE (3 seconds)**

- Host: Rainbow animation on NeoPixels
- Display: "START" text shown
- Audio: `ready.mp3`

**Phase 2: COUNTDOWN (3 seconds)**

- Host: Red blinking NeoPixels
- Display: nothing new (countdown digits are not implemented)
- Audio: Voice counts "Three", "Two", "One"

**Phase 3: GO SIGNAL**

- Host: Green solid NeoPixels
- Display: "GO!" text appears
- Audio: Beep sound
- Joysticks: Start timing

**Phase 4: REACTION (wait for button presses)**

- Joysticks: Detect button press, send reaction time
- Host: prints each time. The ring colour it sets is painted over by the GO animation
- Display: no times (joysticks send them to the host only)

**Phase 5: RESULTS (5 seconds)**

- Serial: Prints winner
- Audio: Victory fanfare
- Display: no results screen
- NeoPixels: rings 1 and 2 green, centre ring rainbow

**Loop**: Returns to IDLE after 5 seconds

## 3. Serial monitor output

An example with made-up times, abridged: audio log lines are left out.

**Host (115200 baud)**:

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

**Joystick (115200 baud)**:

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
