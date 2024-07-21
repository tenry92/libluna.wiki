This article gives an overview on how to get your own game started using libluna.

First, it's suggested to have a certain directory layout. Assuming our project's name is **hero**, create the following directory structure:

* hero/ - this is the whole repository
  * .git/ - created by git
  * hero/ - this will include all the source code and header files
    * main.cpp
  * libs/ - external libraries to use
  * CMakeLists.txt - description on how to build the game

You might be confused about a directory "hero" being there twice. Is is since I'm following the [Canonical Project Structure](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2018/p1204r0.html), which suggests to put the C++ source and header files inside the same directory. If you prefer to separate these files, you may also want to go for "src" and "include/hero" instead.

Next, we need to download libluna into the libs folder. For this, you can use the `git clone` command:

```bash
cd libs
git clone git@github.com:tenry92/libluna.git
```

Now open your project's CMakeLists.txt file and put the following contents:

```cmake
cmake_minimum_required(VERSION 3.12)

project(Hero
  VERSION 0.1.0.0
  DESCRIPTION "Hero Game"
  LANGUAGES CXX
)

add_subdirectory(libs/libluna)

add_executable(hero hero/main.cpp)

target_link_libraries(hero PRIVATE luna)
```

For the main.cpp, let's create a really simple program that changes the background color:

```cpp
// for sin()
#include <cmath>

#include <libluna/Application.hpp>
#include <libluna/Color.hpp>

#ifdef __SWITCH__
#define CANVAS_WIDTH 1920
#define CANVAS_HEIGHT 1080
#else
#define CANVAS_WIDTH 800
#define CANVAS_HEIGHT 600
#endif

using namespace std;
using namespace Luna;

// for use with sin
constexpr double pi = 3.14159265358979323846;

int main(int argc, char **argv) {
  // Instantiate new Luna application.
  // This does not initialize the engine yet, i.e. many functions
  // are not available yet before the ready callback (see below)
  // is executed.
  Application app(argc, argv);

  // Let's keep a global reference to the canvas (window).
  // If we don't keep the reference, the canvas may be garbage
  // collected and the game stops before we even started playing.
  shared_ptr<Canvas> canvas;

  // An internal timer to keep track what background to show.
  double t = 0.f;

  app.whenReady([&]() {
    // This callback is called upon startup when the engine is ready.
    canvas = app.makeCanvas({CANVAS_WIDTH, CANVAS_HEIGHT});

    // On the command line, a specific driver, such as
    // "--video sdl" or "--video opengl" can be selected.
    // Note: SDL does not support 3D graphics.
    canvas->setVideoDriver(app.getDefaultVideoDriver());
  });

  // Register a callback that is called about 60 times per second.
  app.addInterval(60, [&](float elapsedTime) {
    // elapsedTime is the amount of seconds elapsed since the last
    // update. Since the timing can vary slightly, the value is
    // not constant.
    t += elapsedTime * 0.4f;

    ColorRgb baseColor;

    switch (static_cast<int>(t) % 6) {
      case 0:
        // red
        baseColor = ColorRgb{1.0f, 0.f, 0.f};
        break;
      case 1:
        // yellow
        baseColor = ColorRgb{1.0f, 1.f, 0.f};
        break;
      case 2:
        // green
        baseColor = ColorRgb{0.0f, 1.f, 0.f};
        break;
      case 3:
        // cyan
        baseColor = ColorRgb{0.0f, 1.f, 1.f};
        break;
      case 4:
        // blue
        baseColor = ColorRgb{0.0f, 0.f, 1.f};
        break;
      case 5:
        // purple
        baseColor = ColorRgb{1.0f, 0.f, 1.f};
        break;
    }

    float lightness = std::sin(pi * std::fmod(t, 1.0f));

    baseColor.red *= lightness;
    baseColor.green *= lightness;
    baseColor.blue *= lightness;

    // update the background color of the canvas
    canvas->setBackgroundColor(baseColor);
  });

  return app.run();
}
```

Now you can use CMake commands to build the project. On Linux, you can do the following:

```bash
# let's create a directory where to put the build files
mkdir build

# go inside the build directory and configure the project
cd build
cmake ..

# if everything went good during configuration, we can now build
cmake --build .

# and run the built executable
./hero
```

## Building on Windows (MSVC)

To build on Windows using MSVC, it's suggested to make use of **vcpkg** for managing third-party libraries (other than libluna). You need to tell CMake about vcpkg during the configuration:

```bash
cd build
cmake -DCMAKE_TOOLCHAIN_FILE=C:/vcpkg/scripts/buildsystems/vcpkg.cmake ..
```

## Building using devkitPro (Switch)

To build using devkitPro (as of now, only Nintendo Switch is supported), you need to make sure to export `DEVKITPRO` variable in the terminal and select the correct toolchain file. For the Nintendo Switch, you would run the following during configuration:

```bash
cd build
export DEVKITPRO=/opt/devkitpro
cmake -DCMAKE_TOOLCHAIN_FILE=/opt/devkitpro/cmake/Switch.cmake ..
```

## Building for Nintendo 64

The Nintendo 64 version depends on libdragon. There is a dedicated toolchain file `cmake/Nintendo64.cmake` you can specify during configuration:

```bash
cd build
cmake -DCMAKE_TOOLCHAIN_FILE=../libs/libluna/cmake/Nintendo64.cmake ..
```