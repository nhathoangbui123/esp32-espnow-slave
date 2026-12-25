# ESP32 ESP-NOW RC car remote (slave)

Firmware for the remote control of an RC car. The ESP32 reads joysticks and trim knobs with its ADC, then sends the values to the car over ESP-NOW.

It works with [esp32-espnow-master](https://github.com/nhathoangbui123/esp32-espnow-master).

## Inputs

The remote sends five values: `LY`, `RX`, `TRIM1`, `TRIM2` and `TRIM3`. They are read from ADC1 channels 3 to 7.

## Settings

Copy the example file, then fill in your own values. `secrets.h` is ignored by Git.

```bash
cp main/secrets.example.h main/secrets.h
```

Set the receiver MAC address in `main/espnow_basic_config.h`:

```c
#define MY_RECEIVER_MAC {0x12, 0x34, 0x56, 0x78, 0x9A, 0xBC}
```

This must be the MAC address of the car board, not the remote. Use the same data structure and channel on both boards.

## Requirements

- ESP-IDF v4.x. The code uses older driver APIs.

## Build and flash

```bash
idf.py set-target esp32
idf.py build
idf.py -p PORT flash monitor
```
