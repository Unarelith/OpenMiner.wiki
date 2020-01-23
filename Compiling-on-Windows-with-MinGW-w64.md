# Step 1: CMake and MinGW-w64 installation

## CMake

- Install CMake using the CMake Installer: https://cmake.org/download/
    - During CMake installation make sure to **add CMake to system PATH**

## MinGW-w64

- Download MinGW-w64 installer [here](https://jaist.dl.sourceforge.net/project/mingw-w64/Toolchains%20targetting%20Win32/Personal%20Builds/mingw-builds/installer/mingw-w64-install.exe)
- Save the path where you install the program, and install it
- Add this path to your `PATH` environment variable
    - For example: `C:\Program Files (x86)\mingw-w64\i686-8.1.0-posix-dwarf-rt_v6-rev0\mingw32\bin`
    - The `bin` folder should contain `mingw32-make.exe`
    - Go through "Control Panel" - "System" - "Advanced Settings" - "Env. Variables", edit the "PATH" to add it

# Step 2: Libraries installation

## Download already prepared Libraries folder

- You can go directly to step 3 by downloading [this file](https://www.dropbox.com/s/yikj1xeepzmdfad/Libraries.zip?dl=0)
- Extract it to `C:\Libraries` (the `Libraries` folder should contain `SDL2`, `SFML`, etc...)
- You may need to delete `gamekit` folder and do the build steps described below if you have issues related to it

## SDL2

- Download SDL2 **development libraries** for MinGW [here](https://www.libsdl.org/release/SDL2-devel-2.0.10-mingw.tar.gz) (you can check for updates [here](https://www.libsdl.org/download-2.0.php))
- Extract the file to `C:\Libraries\SDL2` (the `SDL2` folder should contain `i686-w64-mingw32` folder)

## SDL2_image

- Downlaod SDL2_image **development libraries** for MinGW [here](https://www.libsdl.org/projects/SDL_image/release/SDL2_image-devel-2.0.5-mingw.tar.gz) (you can check for update [here](https://www.libsdl.org/projects/SDL_image/))
- Extract the file to `C:\Libraries\SDL2_image` (the `SDL2_image` folder should contain `i686-w64-mingw32` folder)

## SDL2_mixer

- Downlaod SDL2_mixer **development libraries** for MinGW [here](https://www.libsdl.org/projects/SDL_mixer/release/SDL2_mixer-devel-2.0.4-mingw.tar.gz) (you can check for update [here](https://www.libsdl.org/projects/SDL_mixer/))
- Extract the file to `C:\Libraries\SDL2_mixer` (the `SDL2_mixer` folder should contain `i686-w64-mingw32` folder)

## SDL2_ttf

- Downlaod SDL2_ttf **development libraries** for MinGW [here](https://www.libsdl.org/projects/SDL_ttf/release/SDL2_ttf-devel-2.0.15-mingw.tar.gz) (you can check for update [here](https://www.libsdl.org/projects/SDL_ttf/))
- Extract the file to `C:\Libraries\SDL2_ttf` (the `SDL2_ttf` folder should contain `i686-w64-mingw32` folder)

## tinyxml2

- Download tinyxml2 source code [here](https://github.com/leethomason/tinyxml2/archive/7.1.0.zip) (you can check for updates [here](https://github.com/leethomason/tinyxml2/releases))
- Extract the ZIP and go to the folder using `cmd.exe` or Windows Powershell (you'll need to run it as adminstrator)
- Run these commands:
    - `cmake . -G "MinGW Makefiles" -DBUILD_SHARED_LIBS:BOOL=OFF`
    - `cmake --build . --config Release`
    - `cmake --install . --config Release --prefix C:\Libraries\tinyxml2`

## glm

- Download glm package [here](https://github.com/g-truc/glm/releases/download/0.9.9.7/glm-0.9.9.7.zip) (you can check for update [here](https://github.com/g-truc/glm/releases))
- Extract the ZIP
- Move the `glm` folder containing `glm.hpp` inside `C:\Libraries\glm\include\` (you should have `C:\Libraries\glm\include\glm\glm.hpp`

## glew

- Download the latest glew package [here](https://sourceforge.net/projects/glew/files/latest/download)
- Extract the file to `C:\Libraries\glew` (the `glew` folder should contain `bin`, `include` and `lib` folders)

## GameKit

- Download the latest GameKit source code [here](https://codeload.github.com/Unarelith/GameKit/zip/master)
- Extract the ZIP and go to the folder using `cmd.exe` or Windows Powershell (you'll need to run it as adminstrator)
- Run these commands:
    - `cmake . -G "MinGW Makefiles"`
    - `cmake --build . --config Debug`
    - `cmake --install . --config Debug --prefix C:\Libraries\gamekit`

## Lua

- Download Lua development libraries [here](https://jaist.dl.sourceforge.net/project/luabinaries/5.3.5/Windows%20Libraries/Static/lua-5.3.5_Win32_mingw6_lib.zip) (you can check for update [here](http://luabinaries.sourceforge.net/))
- Extract the file to `C:\Libraries\lua`
- Move `liblua53.a` into a new folder named `lib`
- The folder `C:\Libraries\lua` should contain `include` and `lib` folders

## SFML

- Download SFML development libraries for MinGW [here](https://github.com/SFML/SFML/releases/download/2.5.1/SFML-2.5.1-windows-gcc-7.3.0-mingw-32-bit.zip) (you can check for updates [here](https://github.com/SFML/SFML/releases))
- Extract the file to `C:\Libraries\SFML` (the `SFML` folder should contain `bin`, `include` and `lib` folders)

# Step 3: Compiling OpenMiner

- Download the latest OpenMiner source code [here](https://codeload.github.com/Unarelith/OpenMiner/zip/master)
- Extract the ZIP and go to the folder using `cmd.exe` or Windows Powershell
- Run these commands:
    - `cmake . -G "MinGW Makefiles"`
    - `cmake --build . --config Debug`

# Step 4: Setting PATH environment variable

- Go through "Control Panel" - "System" - "Advanced Settings" - "Env. Variables", edit the "PATH"
- Add these paths to the variable:
    - `C:\Libraries\glew\bin\Release\Win32`
    - `C:\Libraries\SDL2\i686-w64-mingw32\bin`
    - `C:\Libraries\SDL2_image\i686-w64-mingw32\bin`
    - `C:\Libraries\SDL2_mixer\i686-w64-mingw32\bin`
    - `C:\Libraries\SDL2_ttf\i686-w64-mingw32\bin`
- You may need to restart `cmd.exe` or PowerShell to update the variable

# Step 5: Running OpenMiner

## Using File Explorer

- Copy `server\openminer_server.exe` to the root of the project and run it
- Copy `client\openminer.exe` to the root of the project and run it

## Using cmd.exe

- Open two `cmd.exe` in OpenMiner folder
- In the first one, run `server\openminer_server.exe`
- In the second one, run `client\openminer.exe`

## Using PowerShell

- Open two PowerShell in OpenMiner folder
- In the first one, run `& .\server\openminer_server.exe`
- In the second one, run `& .\client\openminer.exe`

# Troubleshooting

- If you have issues with `libpng16-16.dll`, just copy the `.dll` files from `C:\Libraries\SDL2_image\i686-w64-mingw32\bin` to the root of the project