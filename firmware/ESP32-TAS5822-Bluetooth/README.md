# Firmware

Firmware version **1.0.0**. Turns an ESP32 into a Bluetooth A2DP audio receiver that feeds the [AUDIO5822](https://github.com/juanara-embedded/AUDIO5822) board over I2S and configures its TAS5822 over I2C.

## Architecture

```text
Phone --A2DP--> ESP32 (BluetoothAudio) --I2S--> TAS5822 --PBTL--> Speaker
                ESP32 (TAS5822 + I2CManager) --I2C--^
```

## Modules

| Module | Main functions | Responsibility |
|---|---|---|
| `ESP32-TAS5822-Bluetooth.ino` | `setup()` | Runs the startup sequence. `loop()` is empty |
| `BluetoothAudio` | `begin()` | Configures I2S and starts the A2DP sink |
| `TAS5822` | `TAS5822Initializer::initialize()` | Writes the amplifier configuration |
| `TAS5822Registers` | `Registers[]`, `RegisterCount` | Configuration data from PurePath Console |
| `I2CManager` | `begin()`, `writeRegister()`, `writeData()`, `readRegister()`, `writeRaw()` | I2C access |
| `Logger` | `info()`, `success()`, `warning()`, `error()` | Serial messages with a level prefix |
| `Config.h` | `Config::` | Bluetooth name, I2C address, baud rate |
| `Pins.h` | `Pins::` | I2C and I2S pin map |
| `Version` | `print()` | Project name, author, license and version |

## Startup sequence

1. `Logger::begin()` opens the serial port at 115200 baud.
2. `Version::print()` shows the project information.
3. `I2CManager::begin()` starts I2C (SDA 18, SCL 19).
4. `TAS5822Initializer::initialize()` configures the amplifier at address `0x2D`.
5. `BluetoothAudio::begin()` starts I2S, then the A2DP sink as `ESP32_AUDIO`.
6. `System ready.` is printed.

If steps 3 to 5 report a failure, the firmware stays in an infinite loop.

## Audio format

| Parameter | Value |
|---|---|
| Sample rate | 44.1 kHz |
| Sample width | 16 bits |
| Channels | Stereo over I2S, mixed to mono inside the TAS5822 (−6 dB per channel) |
| I2S mode | Standard (Philips) |

The audio is received and processed by callbacks of the libraries, so `loop()` has no work to do.

## TAS5822 configuration

`TAS5822Registers.cpp` holds a list of two-byte entries, applied in order:

| First byte | Second byte | Action |
|---|---|---|
| Register offset | Value | Single I2C register write |
| `CFG_META_DELAY` (`0xFE`) | Milliseconds | Wait |
| `CFG_META_BURST` (`0xFD`) | Byte count | Send the following bytes in one I2C transaction |

To change the DSP settings (EQ, volume, mixer), edit the project in PurePath Console, export the register sequence and replace the contents of `Registers[]`, keeping the `{ offset, value }` format.

## Known limitations

- The amplifier is configured before the I2S clocks start. Starting I2S first is recommended for loading the DSP settings.
- The sample rate is fixed at 44.1 kHz.
- Burst entries are not used by the current configuration. Test the burst handling before using a sequence that contains them.
- A startup failure stops the program until the board is reset.

## Requirements

- ESP32 with Bluetooth Classic
- Arduino core for ESP32 4.0.0
- ESP32-A2DP 1.8.12

Build and wiring instructions are in the [main README](../README.md).
