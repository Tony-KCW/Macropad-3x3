# Macropad-3x3
# 10-Key Customisable Macropad


A specialised 10 key (3×3 + 1) hot-swappable keyboard with Raspberry Pi micro-controller, Fader and 0.91” I2C OLED display plus a Real Time Clock. Each key also has a reverse mounted SK6812 MINI-E LED.
## Features

- Microcontroller – Raspberry Pi RP2040 with 16MB QSPI NOR Flash
- Switches – Mechanical switches with hot-swap
- RGB LEDs (Very Cool!) – 10 x reverse mounted SK6812 MINI-E addressable RGB LEDs
- Volume Control – Fader linked to ADC3 
- Display – 0.91” 128×32 I2C OLED
- RTC – DS3231M I2C Real Time Clock with coin battery
- Port – USB-C port with ESD protection and 3.3V LDO
- Debug – BOOTSEL and RESET buttons and SWCLK/SWDIO for debugging.
## BOM

[`bom.csv`](bom.csv) 
## Dev Log

[`journal.md`](journal.md)

##Photos
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/e0ee6d97-04dd-4d67-874c-383b1ad7648e" />
## How To Install
-plug in your product and drag the .uf2 file found in /firmware to it and it just works!

##AI Useage
Used AI to assist with the pin outs
## License

This project is released under the [MIT License](LICENSE).
