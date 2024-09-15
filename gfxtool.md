**gfxtool** is an internal tool used to convert between PNG images to "optimized" GFX files (.gfx). A GFX file can contain multiple animation frames, bitmap font characters, palettes and more. After buildling libluna, you'll find the *gfxtool* within libluna's build directory in `native/bin/gfxtool`. You can invoke this program to get a list of available options.

When using the custom CMake function `luna_build_assets()`, this tool is invoked by using the `"gfx"` type. Parameters in the format `key=value` are passed to `gfxtool` as `-key value` or `--key value`.

The following options are supported for converting (encoding) PNG files to GFX:

```
Encode options:
  -r, --rect x,y,w,h      Limit next input image to given rectangle.
  -f, --format FORMAT     Select encoding color format.
                          Supported formats:
                          ci4     4-bit color indexed
                          ci8     8-bit color indexed
                          i4      4-bit grayscale (intensity)
                          i8      8-bit grayscale (intensity)
                          rgba16  5-bit red, 5-bit green, 5-bit blue,
                                  1-bit alpha
                          rgb24   8-bit for red, green and blue
                          rgba32  8-bit for red, green, blue and
                                  alpha (default)
                          ci4 and ci8 are not supported for palettes.
                          When using ci4 or ci8, a palette with
                          matching colors must be defined first.
  -s, --size w,h          Set frame size for following images
  -p, --pal FILE,x[,y]    Insert palette from FILE with given number
                          of colors in the x and y direction.
  -i, --image FILE[,w,h]  Encode given image file as a frameset.
                          If frame size is defined, this image is
                          split into multiple frames.
  -t, --tiles N           The first N frames are used as tiles.
                          Additional frames can be used for
                          animations.
  -a, --anim ANIM         Define an animation. ANIM is a series of
                          0-based frame indices, for example:
                          -a 0,1,2,1
  --tile T,A              Define a tile animation.
                          T is the 0-based tile to animate.
                          A is the 0-based animation to apply.
  --font FILE             Import font from FILE (BMFont format).
                          The given file should refer to a PNG file
                          to use as a texture.
                          Rect definition are ignored for this
                          texture.

  -o, --output FILE       Write GFX file to FILE
```