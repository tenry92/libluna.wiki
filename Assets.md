Since the engine is designed to be highly portable, you can't simply throw high-resolution PNG and audio files into the project. Depending on the target system, you have to consider certain restrictions:

* Memory may be very limited on some platforms
* On some platforms you may prefer the 16-bit RGBA format (5-bit for red, green, blue and 1-bit for alpha)
* Some target systems need pre-compilation of specific asset files

Because of this, assets that are required by your project, must be specified in the CMakeLists.txt, alongside with some settings. A custom tool called "gfxtool" is included in libluna that allows for different kind of visual assets:

* multiple images
* animated images
* images encoded in different color formats (e.g. 32-bit RGBA, 16-bit RGB, 4-bit color indexed etc.)
* tilesets
* fixed-width and variable-width fonts

In order to add the files "assets/texture1.png" and "assets/texture2.png" to the assets and encode it in 32-bit RGBA, you add the following lines to your CMakeLists.txt:

```cmake
include(libs/libluna/cmake/utils.cmake)

# This is where your asset source files are located.
set(ASSETS_INPUT_PATH "${CMAKE_CURRENT_SOURCE_DIR}/assets")

# It's suggested to have a dedicated "data" directory for output.
# This will be used as the folder to include in ROMs.
set(DATA_OUTPUT_PATH "${CMAKE_CURRENT_BINARY_DIR}/data")

# This is where the built assets fill be placed.
# You will find texture1.gfx and texture2.gfx here.
set(ASSETS_OUTPUT_PATH "${DATA_OUTPUT_PATH}/assets")

# Specify the assets to build.
luna_build_assets(
  "texture1.png" "gfx" "f=rgba32"
  "texture2.png" "gfx" "f=rgba32"
)

# If you are creating a ROM (Switch, N64), you must specify the data folder.
# Replace "my_game" with the target name of your executable.
set_property(TARGET my_game PROPERTY ROMFS "${DATA_OUTPUT_PATH}")
```