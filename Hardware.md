#### Boards

Manual build configurations are available for the following RP2040 boards:

| Board | Flash Size | microSD Support | Built-in Display | Remarks |
| ----- | ---------- | ---------- | -------- | ------- |
| [RoundyPi](https://github.com/sbcshop/RoundyPi) | 2 MB | Built-in | Round 1.28" 240x240 GC9A01 | The recommended hardare for tty2pico. Just add an (optional) SD card! |
| Sparkfun Thing Plus RP2040 | 16 MB | Built-in | No | A very high quality board with max flash space and a high speed microSD reader. |
| Raspberry Pi Pico | 2 MB | External | No | The "OG" |
| Pico clones | 16 MB | External | No | Any pin-compatible board with 16MB, this includes boards like the Pimoroni Pico LiPo and generic 16MB USB-C Pico clones |
| Sparkfun Pro Micro RP2040 | 16 MB | No | No | A great option for an inexpensive and easily available board for running from flash. This board only has 1 SPI channel, so no microSD support at the moment. |

Each build is also preconfigured to use an external SPI-based SD reader if supported. See the relevant `boards/[BoardName].ini` file for pin mapping via the `SDCARD_` defines.

#### Displays

In theory tty2pico can support any SPI display controller the TFT_eSPI library supports, though each display requires some custom setup via `build_flags` and its own build in the PlatformIO environment. See the [PlatformIO Configuration](#platformio-configuration) section for more information.

The development focus is on the round GC9A01 based display, though manual build configurations are available for the following displays:

| Resolution | Tech | Module | Driver |
| - | - | - | - |
| 240x240 Round | IPS | [1.28inch LCD Module](https://www.waveshare.com/wiki/1.28inch_LCD_Module) | GC9A01 |
| 320x172 | IPS | [1.47inch LCD Module](https://www.waveshare.com/wiki/1.47inch_LCD_Module) | ST7789V |
| 320x240 | TFT | [2.4inch LCD Module](https://www.waveshare.com/wiki/2.4inch_LCD_Module) | ILI9341 |
| 160x128 | TFT | [1.8inch LCD Module](https://www.waveshare.com/wiki/1.8inch_LCD_Module) | ST7735 |
| 128x128 | OLED | [1.5inch RGB OLED Module](https://www.waveshare.com/wiki/1.5inch_RGB_OLED_Module) | SSD1351 |

All testing has been done against Waveshare branded displays, aside from the RoundyPi. These are common display modules and you can be found from other manufacturers quite easily.

#### MicroSD Readers

tty2pico supports SD readers via the SPI interface that support "full speed", which is typically around 24MHz. A good portion of the external readers out there will support this frequency.

The integrated SD readers of the RoundyPi and the SparkFun Thing Plus RP2040 have been tested to work at a higher speed we'll call OC mode (overclock mode) which will put them around the 44MHz mark. The external SD readers from Adafruit and Sparkfun are known to run at this higher speed as well.

The microSD SPI speed is displayed on the tty2pico startup screen and when then `CMDSHSYSHW` command is executed.

> WARNING: Setting the SPI rate for your microSD reader too high can cause corruption to the SD card. Only use the higher rate OC mode with known working hardware, or you're willing to reformat your card to see if it will work.