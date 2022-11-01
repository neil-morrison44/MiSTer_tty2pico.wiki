## Overview

The tty2pico codebase supports several RP2040 boards and display modules, with the primary development focus being on the RoundyPi and the hardware equivalent Pico-based setup with a GC9A01 display module and SD reader.

## Performance

The RP2040 chip is overclocked to a rate of 266MHz to maximize performance, which is just over double the stock speed and the maximum safe speed to run without needing to adjust timings on critical system components like the flash memory. This effectively doubles the peformance of processing and pushing pixels to the display, which is how tty2pico can animate at 50fps+.

The increased heat from the speed and voltage increases is minimal, so none or minimal passive cooling should suffice. All of the supported boards have been stress tested for 12 or more consecutive hours to ensure stable performance. We haven't come across any short-term issues or damage to the boards due to overclocking, however it's something to keep in mind for long-term installations and use.

## Boards

Manual build configurations are available for the following RP2040 boards:

| Board | Flash Size | microSD Support | Built-in Display | Remarks |
| ----- | ---------- | ---------- | -------- | ------- |
| [RoundyPi](https://github.com/sbcshop/RoundyPi) | 2 MB | Built-in | Round 1.28" 240x240 GC9A01 | The recommended hardare for tty2pico. Just add an (optional) SD card! |
| Sparkfun Thing Plus RP2040 | 16 MB | Built-in | No | A very high quality board with max flash space and a high speed microSD reader. |
| Raspberry Pi Pico | 2 MB | External | No | The "OG" |
| Pico clones | 16 MB | External | No | Any pin-compatible board with 16MB, this includes boards like the Pimoroni Pico LiPo and generic 16MB USB-C Pico clones |
| Sparkfun Pro Micro RP2040 | 16 MB | No | No | A great option for an inexpensive and easily available board for running from flash. This board only has 1 SPI channel, so no microSD support at the moment. |

Each build is also preconfigured to use an external SPI-based SD reader if supported. See the relevant `boards/[BoardName].ini` file for pin mapping via the `SDCARD_` defines.

## Displays

In theory tty2pico can support any SPI display controller the TFT_eSPI library supports, though each display requires some custom setup via `build_flags` and its own build in the PlatformIO environment. See the [PlatformIO Configuration](#platformio-configuration) section for more information.

The development focus is on the round GC9A01 based display, though manual build configurations are available for the following displays:

| Resolution | Tech | Module | Driver |
| - | - | - | - |
| 240x240 Round | IPS | [1.28inch LCD Module](https://www.waveshare.com/wiki/1.28inch_LCD_Module) | GC9A01 |
| 320x172 | IPS | [1.47inch LCD Module](https://www.waveshare.com/wiki/1.47inch_LCD_Module) | ST7789V |
| 320x240 | TFT | [2.4inch LCD Module](https://www.waveshare.com/wiki/2.4inch_LCD_Module) | ILI9341 |
| 160x128 | TFT | [1.8inch LCD Module](https://www.waveshare.com/wiki/1.8inch_LCD_Module) | ST7735 |
| 128x128 | OLED | [1.5inch RGB OLED Module](https://www.waveshare.com/wiki/1.5inch_RGB_OLED_Module) | SSD1351 |

All testing has been done against Waveshare branded displays. These are common display modules and can be found from other manufacturers as well.

## MicroSD Readers

tty2pico supports SD readers via the SPI interface and defaults to a rate of 25MHz. A good portion of the external readers out there will support this frequency.

The integrated SD readers of the RoundyPi and the SparkFun Thing Plus RP2040 have been tested to work at a higher speed we'll call Max mode which will put them around the 44MHz mark. The external SD readers from Adafruit and Sparkfun are reported to run at this higher speed as well.

See the `sdMode` option in [Configuration](https://github.com/neil-morrison44/MiSTer_tty2pico/wiki/Configuration) all available options.

The microSD SPI speed is displayed on the tty2pico startup screen and when the `CMDSHSYSHW` command is executed.

> WARNING: Setting the SPI rate for your microSD reader too high can cause corruption to the SD card. Only use the higher rate OC mode with known working hardware, or you're willing to reformat your card if the OC mode fails.

## MicroSD Cards

microSD cards up to 128GB have been tested to work, though larger likely will as well. The recommended and supported file system format for SD is exFAT. This will allow near instant loading of the tty2pico device as USB Mass Storage, which then allows the rest of the tty2pico application to run smoothly.

Using FAT32 from microSD does work, however it's not a supported format. The cluster size must be very large when formatting the card to ensure as little delay as possible when processing the 10's of thousands of SD reads it takes to mount a FAT volume, which the data transfer rate from SD will bottleneck. An 8GB card was tested by formatting as FAT32 with 32k cluster size and it worked "OK", as in took several seconds to show as a drive on the computer but overall worked fine.
