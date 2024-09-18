libluna supports multiple targets, including video game consoles. Depending on the target system, you are limited regarding possible display resolutions, texture sizes, color depth, audio capabilities and more. This article gives an overview of these limitations.

## Display resolution

**N64:**
* 256x240 (16:15)
* 320x240 (4:3)
* 512x240 (16:15 high-res progressive)
* 640x240 (4:3 high-res progressive)
* 512x480 (16:15 interlaced)
* 640x480 (4:3 interlaced)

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