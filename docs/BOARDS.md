# Will Kanti talk on my board?

## Kanti Tiny, the voice in this repository

Kanti Tiny has run on a real ESP32-C3 and a real ESP32-P4. It has not run on the other boards yet, and their speeds are estimates. If you try one, please [open an issue](https://github.com/kantiai/kanti-tts/issues) with the board, the sentence and the seconds it took.

| Board | Fits | RAM in bytes | Seconds of work for each second of speech, estimated unless it says measured | Ran in an emulator of | Real board |
|---|---|---:|---|---|---|
| ESP32-S3 N16R8 | Yes | 535,872 | 0.56 to 0.97 | the chip: ESP32-S3 with 8 MB of PSRAM | Not yet |
| Arduino Nano ESP32 | Yes | 535,872 | 0.56 to 0.97 | the chip: ESP32-S3 with 8 MB of PSRAM | Not yet |
| ESP32-S3 N8R2 | Yes | 535,872 | 0.60 to 1.09 | the chip: ESP32-S3 with 2 MB of PSRAM | Not yet |
| ESP32 with PSRAM (WROVER) | Yes | 518,400 | 5.0 to 23 | the chip: ESP32 with 4 MB of PSRAM | Not yet |
| ESP32-P4 with PSRAM | Yes | 531,696 | 0.50, measured |  | Olimex ESP32-P4-PC: 50 of 50 sentences, every sample right |
| ESP32-S31 with PSRAM | Yes | ~532,000 | 0.772, measured |  | Waveshare ESP32-S31-Zero (v0.0, 320 MHz): 50 of 50 sentences, every sample right ([notes](ESP32-S31.md)) |
| Raspberry Pi Pico 2, Arm cores | Yes | 518,384 | 7.9 to 33 | the processor only: Cortex-M33 | Not yet |
| Raspberry Pi Pico 2, RISC-V cores | Yes | 518,400 | 14 to 85 | the processor only: 32-bit RISC-V | Not yet |
| Teensy 4.1 | Yes | 518,384 | 1.4 to 7.2 | the processor only: Cortex-M7 | Not yet |
| NUCLEO-H743ZI2 | Yes | 518,384 | 1.8 to 8.9 | the processor only: Cortex-M7 | Not yet |
| ESP32-C3 | Yes | 293,580 | 6.0, measured | the chip: ESP32-C3 | 9 of 9 runs, every sample right |
| ESP32-S3 without PSRAM (N8) | Yes | 297,936 | Not known yet | the chip: ESP32-S3 without PSRAM | Not yet |
| ESP32 without PSRAM (WROOM) | No |  |  |  |  |
| ESP32-C6 | No |  |  |  |  |
| ESP8266 NodeMCU | No |  |  |  |  |
| Raspberry Pi Pico, Pico W | No |  |  |  |  |
| STM32F407 Discovery | No |  |  |  |  |
| nRF52840 DK | No |  |  |  |  |
| Arduino Uno R4 Minima | No |  |  |  |  |

- **ESP32-C3:** measured on a real board with its own build, which keeps the tables in flash. RAM is the most that was in use. [Numbers and build steps](ESP32-C3.md).
- **ESP32-P4:** measured on a real board, on both cores with the vector unit. In plain C it is 5.64. [Numbers and build steps](ESP32-P4.md).
- **ESP32-S3 without PSRAM:** fits with the tables in flash. [How to build it](ESP32-S3.md#without-psram).
- **Fits:** a small test program with the voice was built for each board and its memory added up. RAM includes the stacks. Flash is between 257 and 281 KB, in thousands of bytes, and more for the two builds above. Your own program, Wi-Fi and sound output come on top.
- **Pico 2:** the voice takes nearly all of its 520 KB of RAM.
- **ESP32 and ESP32-S3:** part of the RAM sits in PSRAM. [Build notes for the ESP32-S3](ESP32-S3.md).
- **Below 1** means the chip works faster than the speech plays. The ESP32-S3 numbers use both cores.

### What the emulators show

Each run made three sentences: "Hello, I am Kanti.", "Your timer is done." and "Have a nice day." Every sample was the same as in the desktop build. The ESP32-S3 ran with 2, 4 and 8 MB of PSRAM. The ESP32-C3 and the ESP32-S3 without PSRAM made all 50 test sentences.

"The processor only" means that an emulator with the same kind of processor ran the voice. The board's own memory and other parts were not there.

An emulator does not show the speed of a chip. The estimates come from counted instructions and from what we know of each chip's memory.

## Our earlier 16 kHz voice, the one in the film

This is not Kanti Tiny, and it sounds rougher. The firmware of our earlier voice is not in this repository.

| Board | Fits | Seconds of work for each second of speech | Ran in an emulator of | Real board |
|---|---|---|---|---|
| ESP32-S3 N16R8 | Yes | 5.2 to 24, estimated |  |  |
| Arduino Nano ESP32 | Yes | 5.2 to 24, estimated |  |  |
| ESP32-S3 N8R2 | Yes | 5.2 to 24, estimated |  |  |
| ESP32 with PSRAM (WROVER) | Yes | 5.2 to 24, estimated |  |  |
| ESP32-P4 with PSRAM | Yes | 3.0 to 14, estimated |  |  |
| Raspberry Pi Pico 2, Arm cores | Yes | 8.0 to 36, estimated |  |  |
| Raspberry Pi Pico 2, RISC-V cores | Yes | 8.0 to 36, estimated |  |  |
| Teensy 4.1 | Yes | 1.5 to 9.3, estimated |  |  |
| NUCLEO-H743ZI2 | Yes | 1.7 to 8.6, estimated |  |  |
| ESP32-C3 | Yes | 12.6, measured | ESP32-C3 | 20.6 s for one hello. All 9 runs gave the right samples |
| ESP32-S3 without PSRAM (N8) | Yes | 5.2 to 24, estimated |  |  |
| ESP32 without PSRAM (WROOM) | Yes | 5.2 to 24, estimated | ESP32 |  |
| ESP32-C6 | Yes | 7.5 to 34, estimated |  |  |
| ESP8266 NodeMCU | Yes | 25.9, measured | ESP8266 processor | 42.0 s for one hello, heard through a speaker |
| Raspberry Pi Pico, Pico W | Yes | 10 to 47, estimated | Cortex-M0, in place of M0+ |  |
| STM32F407 Discovery | Yes | 6.7 to 28, estimated | STM32F405, in place of F407 |  |
| nRF52840 DK | Yes | 18 to 74, estimated |  |  |
| Arduino Uno R4 Minima | No |  |  |  |

The ESP32-C3 made three sentences, three times each. All nine had the same samples as the desktop build. [More about the ESP8266 and ESP32-C3 runs](ESP8266.md).
