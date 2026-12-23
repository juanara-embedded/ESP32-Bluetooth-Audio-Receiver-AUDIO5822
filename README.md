# ESP32 Bluetooth Audio Receiver using the AUDIO5822 Board

Bluetooth (A2DP sink) audio receiver built with an ESP32 and the [AUDIO5822](https://github.com/juanara-embedded/AUDIO5822) board, a mono Class-D amplifier based on the Texas Instruments TAS5822.

Pair your phone or computer with `ESP32_AUDIO`, play any audio, and hear it through a speaker connected to AUDIO5822.

> This repository contains the **application**. Schematics, PCB, BOM and manufacturing files are in the [AUDIO5822 hardware repository](https://github.com/juanara-embedded/AUDIO5822).

## Demo

[Video de prueba de audio](test/demo_AUDIO5822.mp4)

## System overview

![System block diagram](hardware/documentation/ESP32_BLUETOOTH_AUDIO5822.png)

1. The audio source streams to the ESP32 over Bluetooth A2DP.
2. The ESP32 decodes the stream to 16-bit stereo PCM and sends it over I2S.
3. At startup, the ESP32 configures the TAS5822 over I2C.
4. The TAS5822 DSP mixes left and right into one channel and drives the speaker in PBTL (mono) mode.

## Hardware required

- ESP32 development board with **Bluetooth Classic** (original ESP32). ESP32-S2, S3, C3 and C6 do not support A2DP.
- AUDIO5822 board
- Speaker (6 Ω used in this project)
- 12 V power supply for the amplifier (PVDD)
- 3 × 4.7 kΩ resistors (pull-ups for SDA, SCL and PDN)

## Wiring

| ESP32 | AUDIO5822 | Function |
|---|---|---|
| GPIO18 | SDA | I2C data (4.7 kΩ pull-up to 3.3 V) |
| GPIO19 | SCL | I2C clock (4.7 kΩ pull-up to 3.3 V) |
| GPIO26 | SCLK | I2S bit clock |
| GPIO25 | LRCLK | I2S word select |
| GPIO22 | SDIN | I2S audio data |
| 3.3V | +3.3V | Logic supply |
| GND | GND | Common ground |

Other connections:

- **PDN:** pull up to 3.3 V with 4.7 kΩ.
- **Power:** 12 V supply to the +V input.
- **Speaker:** between OUT+ and OUT−. Do not connect either output to ground.
- **ADR/FAULT and SDOUT:** leave unconnected.

## Software requirements

- Arduino IDE
- [Arduino core for ESP32](https://github.com/espressif/arduino-esp32) 4.0.0 (provides `ESP_I2S.h`)
- [ESP32-A2DP](https://github.com/pschatzmann/ESP32-A2DP) 1.8.12 by Phil Schatzmann

## Build and upload

1. Clone this repository:
   ```bash
   git clone https://github.com/juanara-embedded/ESP32-Bluetooth-Audio-Receiver-AUDIO5822.git
   ```
2. Install ESP32-A2DP: download it as a ZIP, then **Sketch → Include Library → Add .ZIP Library**.
3. Open `firmware/ESP32-TAS5822-Bluetooth/ESP32-TAS5822-Bluetooth.ino`.
4. Select your ESP32 board and port. If the sketch does not fit, choose **Tools → Partition Scheme → Huge APP**.
5. Upload.

## Usage

1. Power the amplifier and the ESP32.
2. Open the Serial Monitor at **115200 baud** and wait for `[SUCCESS] System ready.`
3. Pair with **ESP32_AUDIO** from your device.
4. Start playback at a low volume.

## Configuration

| Setting | File | Default |
|---|---|---|
| Bluetooth name | `Config.h` | `ESP32_AUDIO` |
| TAS5822 I2C address | `Config.h` | `0x2D` (15 kΩ on ADR) |
| Serial baud rate | `Config.h` | `115200` |
| I2C and I2S pins | `Pins.h` | See wiring table |

## Firmware structure

See the [firmware documentation](firmware/README.md) for details.

| File | Responsibility |
|---|---|
| `ESP32-TAS5822-Bluetooth.ino` | Startup sequence |
| `BluetoothAudio.*` | A2DP sink and I2S output (44.1 kHz, 16-bit, stereo) |
| `TAS5822.*` | Applies the amplifier configuration |
| `TAS5822Registers.*` | Register and DSP sequence exported from PurePath Console |
| `I2CManager.*` | I2C read and write functions |
| `Logger.*` | Serial log messages |
| `Config.h`, `Pins.h`, `Version.*` | Settings, pin map and firmware version |

## Troubleshooting

| Symptom | Check |
|---|---|
| `I2C writeRegister failed` | SDA/SCL wiring, pull-ups, 3.3 V, common ground and PDN high |
| Device pairs but there is no sound | 12 V supply, I2S wiring and speaker connection |
| `ESP32_AUDIO` does not appear | Serial Monitor errors: Bluetooth only starts if the amplifier initializes |

## Author

**Juan Antonio Rodríguez Alcaraz** · [@juanara-embedded](https://github.com/juanara-embedded)

## License

Released under the [MIT License](LICENSE).
