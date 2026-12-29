# STM32 Blue Pill Blink

Minimal C firmware for the STM32F103C8T6 Blue Pill. It uses STM32Cube HAL to toggle the active-low onboard LED on PC13 every 500 ms.

## Build

Install [PlatformIO Core](https://docs.platformio.org/en/latest/core/installation/index.html), then run this from the repository root. You can build with the board disconnected.

```sh
pio run
```

## Flash

Check the chip marking when you have the board. This project uses PlatformIO's `bluepill_f103c8` target. Connect a compatible ST-Link probe to the board's SWD header and power the board. Then run:

```sh
pio run -t upload
```

The expected result is one full blink per second.
