**English** · [繁體中文](README.zh-TW.md)

# wholeTest

The hardware check I ran before writing [Reaction Time Duel](https://github.com/Hydr0neFN/ReactionTimeDuel): can one ESP32 drive five LED rings and a speaker, reach a touch display and two joysticks over ESP-NOW, and time a button press? Three small programs, two players, one reaction round on repeat. Archived; the real game lives in the other repo.

## One round

```mermaid
sequenceDiagram
    participant D as Display (ESP32-S3)
    participant H as Host (ESP32)
    participant J as 2 joysticks (ESP8266)
    H->>D: IDLE, 3, 2, 1, GO (broadcast)
    H->>J: the same broadcast
    Note over J: GO starts the timer
    J->>H: reaction time in ms
    Note over H: winner on serial, 5 s, again
```

The host idles for 3 s, counts down three times one second, then says GO. There is no random delay, so you can learn the rhythm. A button already held down at GO is a penalty, and so is no press within 10 s.

## What you get

- LED rings: rainbow, blinking red on the countdown, green at GO.
- Speaker (through an I2S amplifier): "ready", "three, two, one", a beep, a fanfare for the winner.
- Reaction times and the winner: on the host's serial monitor, 115200 baud.

Known gaps in the code as it stands:

- `display_test.cpp` never sets the Wi-Fi channel, while the other two set channel 6. Expect the display to hear nothing until you add that call.
- The display would show "START", "GO" and the player circles only. It gets no reaction times.
- The host colours a ring red or green per player, but the GO animation paints over it at once.

## Wiring

| Board | Pin | Goes to |
|---|---|---|
| Host | GPIO4 | NeoPixel data (5 rings of 12) |
| Host | GPIO25 / 26 / 27 | I2S DOUT / BCLK / LRC (MAX98357A) |
| Joystick | GPIO14 | button to ground (internal pull-up) |

The display is a 7" 800x480 ESP32-S3 touch board with a parallel RGB panel. The programs address each other by hard-coded MAC, so put your own in; see [Hardware](docs/hardware.md).

## Build

PlatformIO.

```bash
pio run -e display_test -t upload
pio run -e host_test -t upload
pio run -e host_test -t uploadfs        # the MP3 files, from data_host/
pio run -e joystick_test -t upload      # joystick 1
pio run -e joystick2_test -t upload     # joystick 2
```

The UI images are compiled into the display firmware, so it needs no file upload.

## More

- [Setup](docs/setup.md): repo layout, files, joystick IDs.
- [Testing](docs/testing.md): power-on order and expected serial output.
- [Troubleshooting](docs/troubleshooting.md).

## License

MIT License, see [LICENSE](LICENSE). Educational project, Reaction Reimagined Game.
