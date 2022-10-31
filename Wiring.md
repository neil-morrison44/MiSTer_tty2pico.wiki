## Overview

The pin mappings provided are for the required data pins for operation. Connect your display to the corresponding `TFT_` pins and your optional external SD reader to the corresponding `SD_` pins.

You will of course also need to connect to the necessary power pin(s) for your devices. For the GC9A01, that would be the `3V3(OUT)` pin on the Pico. An ILI9341 display will want 5v power, so that would be better connected to the `VBUS` or `VSYS` pins.

If you have an external SD reader you will need to hook it up to the `3V3(OUT)` pin, possibly sharing it with the display.

If you're using a RoundyPi you don't have to worry about any of this 😁

## Pin Mappings

### Raspberry Pi Pico and Clones

<p align="center"><img src="https://raw.githubusercontent.com/FeralAI/MiSTer_tty2pico/feature/docs/arduino/docs/images/RaspberryPiPico_PinMapping.png" alt="tty2pico Raspberry Pi Pico Pin Mapping" height="600"></p>

### Sparkfun Thing Plus RP2040

<p align="center"><img src="https://raw.githubusercontent.com/FeralAI/MiSTer_tty2pico/feature/docs/arduino/docs/images/SparkFunThingPlusRP2040_PinMapping.png" alt="tty2pico Raspberry Pi Pico Pin Mapping" height="600"></p>

### Sparkfun Pro Micro RP2040

\**microSD unsupported at this time*

<p align="center"><img src="https://raw.githubusercontent.com/FeralAI/MiSTer_tty2pico/feature/docs/arduino/docs/images/SparkFunProMicroRP2040_PinMapping.png" alt="tty2pico Raspberry Pi Pico Pin Mapping" height="450"></p>
