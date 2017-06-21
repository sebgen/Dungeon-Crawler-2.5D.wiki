Welcome to the Dungeon-Crawler-2.5D wiki!

<br>

[Scripting documentation](https://github.com/sebgen/Dungeon-Crawler-2.5D/wiki/Scripting)

<br>

# How to build

## Windows
- Open CMake GUI (can download from here: https://cmake.org/download/)
- In "Where is the srouce code", browse to the repository folder containing CMakeLists.txt
- In "Where to build the binaries", chose any folder (i.e. subfolder "/build")
- Make sure the directory can be written to (to prevent MSB3073 error)
- Configure
- Build
- Open Visual Studio project
- Build DungeonCrawler project (IN RELEASE CONFIGURATION - Debug will be very slow!)

<br>

## Web Assembly
- Make sure you have Emscripten installed (https://developer.mozilla.org/en-US/docs/WebAssembly/C_to_wasm)
- Also make sure you have newest version of Python 2.x installed
- Run emcc_generate.py
- Run emcc_build.bat
- Find your webpage in the "webbuild" sub folder