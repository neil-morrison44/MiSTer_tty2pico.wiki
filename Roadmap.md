## TODO

* [ ] Implement support for whatever commands make sense from [tty2oled](https://github.com/venice1200/MiSTer_tty2oled/wiki/Command_v2):
  * General
    * [ ] CMDCON - Set display brightness
    * [ ] CMDHWINF - Similar to tty2pico `CMDGETSYS`
    * [ ] CMDRESET - Reset the MCU
  * Drawing
    * [ ] CMDCLSWU - Clear the display buffer without updating the display
    * [ ] CMDGEO - Show Geometric Figures (maybe?)
    * [ ] CMDDUPD - Update Display Content (write Display Buffer to Screen)
  * Dynamic Loading
    * [ ] CMDAPD - Announce picture data (for loading from MiSTer storage)
    * [ ] CMDSPIC - Show actual loaded Picture on Display (for loading from MiSTer storage)
* [ ] Handle remaining parameter variations for existing commands
  * [ ] CMDSAVER
  * [ ] CMDTXT
* [ ] Add support for transition effects (is this possible with the limited RAM?)
* ~~[ ] Add JPEG support~~
* [ ] Multicore support (one for logic, the other for draw calls)
* [ ] Add support for other fast chips like ESP32 and ESP32-S3
* [ ] Create variant of existing GC9A01 holder for the RoundyPi
* [ ] Modify the [MiSTer Multisystem dust cover](https://www.printables.com/model/159379-mister-multisystem-v5-2022-classic-gaming-console-/files) to support GC9A01/RoundyPi and possibly other display modules

## Refactoring and Optimizations

**Remove Arduino String dependency**

Consider replacing instances of Arudino `String` with `std::string` or `const char *`, at least in platform-specific areas of code that could be modularized.

**Refactor Display Logic**

Display logic is in a bunch of global methods and tracking variables. We can make this more flexible by creating a base `Scene` class (or whatever naming) and then extend for each type of display logic, like `PngScene`, `GifScene`, `InfoScreenScene`, etc. This base display class has a static reference to the `TFT_eSprite` used as the display buffer, then we keep whatever `Scene` subclass in memory while it's used. This should allow easier composing of complex display sequences and transitions between display states.

**Replace Instances of `Serial` with `TTY_SERIAL`**

Use the define instead of the imported global object when intending to output data to client.
