## Overview

tty2pico supports displaying transparent PNG, static GIF and animated GIF images from the `/logos/` folder of your storage device. For all image types, the images should be the same resolution or smaller than the display size to ensure proper output.

If an image is smaller than the display, the image will be automatically centered and the top-left pixel of the image will be used to fill the space. If that top-left pixel is transparent, that transparency is used and then blended with the configured background color (defaults to black) instead.

## PNG Files

PNG files should be saved in a non-interlaced RGB or RGBA pixel format, as they will be converted to RGB565 values for display. We've also found success using image optimization tools such as [imagemin](https://www.npmjs.com/package/imagemin) and [imageOptim](https://imageoptim.com/mac) to compress the files and possibly increase compatibility.

## GIF Files

Both static and animated GIF files are currently supported, minus transparency at the moment. The performance of GIF files found in the wild can vary greatly. You can try something like [Ezgif.com](https://ezgif.com/optimize) to resize and try optimization steps like using a single color table for all frames, reducing color depth or adjust frame counts and timings. Compression can work but doesn't always produce great results. The optimize transparency option can greatly reduce file size, but usually in a very destructive manner to the output when using anything but the `0%` value. If running from an SD then file size shouldn't be too much of a concern, as the images are streamed from the SD card as they're animated.

By default an animated GIF will only play once through the animation cycle targeting the intetended frame delay from the file. To force a GIF file to play on a continuous loop, add a `.loop` to the filename, like `sega.loop.gif`. To force a GIF file to play without a frame delay (no FPS limit), add a `.fast` to the filename, like `gba.fast.gif`.

Both of these can be added to a file to make it playback at top speed on repeat: `sonic.loop.fast.gif`
