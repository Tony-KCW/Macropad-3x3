# Macropad-3x3
# RP2040 10-Key Custom Macropad

A custom 10-key (3x3 + 1) hot-swap mechanical macropad built around a bare **Raspberry Pi RP2040** microcontroller, featuring a 45mm linear slide potentiometer, a 0.91" I2C OLED display, a battery-backed DS3231M Real-Time Clock (RTC), and per-key reverse-mount SK6812 MINI-E addressable RGB LEDs.

## Features

- Microcontroller: Raspberry Pi RP2040 (`QFN-56`) with 16MB QSPI NOR Flash (`W25Q128JVS`) 
- Keyboard Matrix: mechanical switches with Kailh hot-swap sockets
- Per-Key RGB Lighting: 10x reverse-mount SK6812 MINI-E addressable RGB LEDs shining upward through PCB cutouts
- Analog Control: 45mm linear slide potentiometer (`10kΩ`) connected to `ADC3` (`GP29`)
- Display: 0.91" `128x32` I2C OLED screen (`ER-OLEDM0.91`)
- Hardware RTC: DS3231M I2C Real-Time Clock with CR1220 coin cell backup battery
- Connectivity & Protection:USB-C 2.0 receptacle (`16-pin`) with **USBLC6-2SC6** ESD protection, 27Ω series termination resistors, and `AP2112K-3.3` 3.3V LDO regulator
- Onboard Controls & Debug: Dedicated `BOOTSEL` and `RESET` tactile switches plus `SWCLK` / `SWDIO` debug test points

## Bill of Materials

See [`bom.csv`](bom.csv) for the full component list, values, packages, and quantities.

## Development Log

See [`journal.md`](journal.md) for dated build progress and Lapse screen capture records.

##Photos
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/e0ee6d97-04dd-4d67-874c-383b1ad7648e" />

##AI Useage
Used AI to help me with the pinouts
## License

This hardware design is open-source under the [MIT License](LICENSE).
