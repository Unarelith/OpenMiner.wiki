**IMPORTANT:** This page is supposed to work, but I ran into very weird issues while using MSVC, so I recommend using [Compiling on Windows with MinGW-w64](https://github.com/Unarelith/OpenMiner/wiki/Compiling-on-Windows-with-MinGW-w64) instead.

# Dependencies installation

## CMake

- Install CMake using the CMake Installer: https://cmake.org/download/
    - During CMake installation make sure to **add CMake to system PATH**

## tinyxml2

- Download latest version of tinyxml2 as a ZIP [here](https://github.com/leethomason/tinyxml2/releases)
- Extract tinyxml2 zip
- Go to the tinyxml2 folder and run these commands:
    - `cmake .`
    - `cmake --build . --config Release`
    - `cmake --install . --config Release` (this commands needs administrator rights)
- Move `C:\Program Files (x86)\tinyxml2` to `C:\Libraries\tinyxml2`

## glm

- Download latest version of glm as a ZIP [here](https://github.com/g-truc/glm/releases)
- Extract glm zip
- Move `glm\glm` folder to `C:\Libraries\glm\include\glm` so that you have `C:\Libraries\glm\include\glm\glm.hpp` available

## SDL2

- Download latest version of SDL2 **development libraries** [here](https://www.libsdl.org/download-2.0.php)
- Extract SDL2 zip
- Move SDL2 folder containing `include` and `lib` to `C:\Libraries\SDL2`

## SDL2_image

- Download latest version of SDL2_image **development libraries** [here](https://www.libsdl.org/projects/SDL_image/)
- Extract SDL2_image zip
- Move SDL2_image folder containing `include` and `lib` to `C:\Libraries\SDL2_image`

## SDL2_mixer

- Download latest version of SDL2_mixer **development libraries** [here](https://www.libsdl.org/projects/SDL_mixer/)
- Extract SDL2_mixer zip
- Move SDL2_mixer folder containing `include` and `lib` to `C:\Libraries\SDL2_mixer`

## SDL2_ttf

- Download latest version of SDL2_ttf **development libraries** [here](https://www.libsdl.org/projects/SDL_ttf/)
- Extract SDL2_ttf zip
- Move SDL2_ttf folder containing `include` and `lib` to `C:\Libraries\SDL2_ttf`

## glew

- Download glew binaries [here](http://glew.sourceforge.net/index.html)
- Extract glew zip
- Move glew folder containing `include` and `lib` to `C:\Libraries\glew`

## Lua

- Download latest Lua binaries [here](http://luabinaries.sourceforge.net/)
- Extract Lua zip
- Move lua folder containing `include` to `C:\Libraries\lua`
- Move `.lib` file into new `lib` folder

## SFML

- Download latest SFML binaries [here](https://github.com/SFML/SFML/releases)
- Extract SFML zip
- Move SFML folder to `C:\Libraries\SFML`

## GameKit

- Download latest source files of GameKit [here](https://codeload.github.com/Unarelith/GameKit/zip/master)
- Extract GameKit zip
- Go to the GameKit folder and run these commands:
    - `cmake .`
    - `cmake --build . --config Debug`
    - `cmake --install . --config Debug` (this commands needs administrator rights)
- Move `C:\Program Files (x86)\gamekit` to `C:\Libraries\gamekit`

# Build OpenMiner

- Download latest OpenMiner source [here](https://codeload.github.com/Unarelith/OpenMiner/zip/master)
- Extract OpenMiner zip
- Go to the GameKit folder and run these commands:
    - `cmake .`
    - `cmake --build . --config Debug`

# Set environment variable PATH to find DLL files

- Press Windows key and type "env", you should see something like "Edit environment variables", click on that
- On the popup, select "Environment variables..."
- Select "Path" and click "Edit..."
- Add these paths to the variable:
    - `C:\Libraries\glew\bin\Release\Win32`
    - `C:\Libraries\SDL2\lib\x86`
    - `C:\Libraries\SDL2_image\lib\x86`
    - `C:\Libraries\SDL2_mixer\lib\x86`
    - `C:\Libraries\SDL2_ttf\lib\x86`
    - `C:\Libraries\SFML\bin`
    - `C:\Libraries\tinyxml2\bin`
- Press "Ok" on all the windows

# Running OpenMiner

- Copy `server/Release/openminer_server.exe` and `client/Release/openminer.exe` to the root of the project
- Run `openminer_server.exe`
- Run `openminer.exe`

# Troubleshooting

- If you have issues with `libpng16-16.dll`, just copy the `.dll` files from `C:\Libraries\SDL2_image\lib\x86` to the root of the project