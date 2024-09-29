libluna supports multiple targets, including video game consoles. Depending on the target system, you are limited regarding possible display resolutions, texture sizes, color depth, audio capabilities and more. This article gives an overview of these limitations.

## Display resolution

* **N64:**
  * 256x240 (16:15)
  * 320x240 (4:3)
  * 512x240 (16:15 high-res progressive)
  * 640x240 (4:3 high-res progressive)
  * 512x480 (16:15 interlaced)
  * 640x480 (4:3 interlaced)
* **Nintendo DS:** 256x192 (4:3) per screen
* **Nintendo 3DS:**
  * top: 400x240 (15:9)
  * bottom: 320x240 (4:3)
* **Nintendo Switch:**
  * handheld: 1280x720 (16:9)
  * docked: 1920x1080 (16:9)

## Texture size

### N64

On the N64, the max texture size is limited to 4096 bytes. The dimensions depend on the color format of the texture:

| Format | Limit (square) | Limit (texels) | Description |
| ------ | ----- | ---- | -------------------------------------------- |
| RGBA32 | 32x32 | 1024 | 32-bit texels |
| RGBA16 | 44x44 | 2048 | 16-bit texels, only 1 bit of alpha. |
| CI8    | 43x43 | 2048 | 256 colors, with palette |
| CI4    | 64x64 | 4096 | 16 colors, with palette |

libluna allows you to draw sprites using larger textures by splitting the texture into 32x32 textures under the hood.

## Tileset

Systems, that support tile maps and tilesets natively (such as the Nintendo DS) are usually limited to certain tile sizes and a maximum number of tiles. libluna will handle the tile size transparently, given it's a multiple of **8x8 pixels per tile** (such as 16x16 or 32x32). The very first 8x8 tile should be blank if empty tiles are desired.

The suggested to have a maximum of **1024 8x8 tiles**. These tiles fit within a square image of **256x256 pixels**.

Each tile can be **flipped** on either axis and choose one of **16 palettes** if the pixels are encoded in 4 bpp (16 colors).