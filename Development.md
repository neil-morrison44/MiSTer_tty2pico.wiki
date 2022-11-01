## Overview

The project is configured to use PlatformIO for development targeting the [Arduino-Pico](https://github.com/earlephilhower/arduino-pico) core.

### Dependencies

All platform, framework and external library dependencies required to build will be automatically downloaded by PlatformIO when executing a build. The external library dependencies are:

* adafruit/Adafruit SPIFlash@4.0.0
* adafruit/Adafruit TinyUSB Library@1.14.4
* adafruit/SdFat - Adafruit Fork@2.2.1
* bitbank2/AnimatedGIF@1.4.7
* bitbank2/PNGdec@1.0.1
* bodmer/TFT_eSPI@2.4.78
* gyverlibs/UnixTime@1.1

### PlatformIO Configuration

A PlatformIO build environment is defined for each supported board. The `platformio.ini` file defines some base build parameters and imports shared configurations for each board from the and `env/` folder. The `.ini` files in the `boards/` and `displays/` folders are used to compose the files in the `env/` folder using the `tools/generate-environments.py` Python script.

If you would like to add a build for a board/display that isn't supported:

* Copy one of the existing `.ini` files in the `boards/` and/or `displays/` and rename
* Update the file(s) with your new parameters. Make sure to rename the sections in at the top in `[]`.
* Run the `tools/generate-environments.py` script to generate your environment(s)
* If using PlatformIO in VS Code run `PlatformIO: Refresh Project Tasks` from the Command Palette to update the cached tasks in the IDE
