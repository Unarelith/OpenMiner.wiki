**Note:** We recommend using the [MinGW guide](https://github.com/Unarelith/OpenMiner/wiki/Compiling-on-Windows-with-MinGW-w64) instead of this one.

## **THIS GUIDE IS OUTDATED AND MAY NOT WORK WITH CURRENT OPENMINER VERSION!**

# Step 1: CMake installation

- Install CMake using the CMake Installer: https://cmake.org/download/
    - During CMake installation make sure to **add CMake to system PATH**

# Step 2: Libraries installation

## Download already prepared Libraries folder

- You can go directly to step 3 by downloading [this file](https://www.dropbox.com/s/cp9obqwhj1csz5b/Libraries-MSVC.zip?dl=0) (this package is different from the one for MinGW)
- Extract it to `C:\Libraries` (the `Libraries` folder should contain `SDL2`, `SFML`, etc...)
- You may need to delete `gamekit` folder and do the build steps described below if you have issues related to it

## tinyxml2

- Download latest version of tinyxml2 as a ZIP [here](https://github.com/leethomason/tinyxml2/releases)
- Extract tinyxml2 zip
- Go to the tinyxml2 folder and run these commands:
    - `cmake . -G "Visual Studio 15 2017"`
    - `cmake --build . --config Release`
    - `cmake --install . --config Release --prefix C:\Libraries\tinyxml2` (this commands needs administrator rights)

## glm

- Download latest version of glm as a ZIP [here](https://github.com/g-truc/glm/releases)
- Extract glm zip
- Move `glm\glm` folder to `C:\Libraries\glm\include\glm` so that you have `C:\Libraries\glm\include\glm\glm.hpp` available

## glew

- Download glew binaries [here](http://glew.sourceforge.net/index.html)
- Extract glew zip
- Move glew folder containing `include` and `lib` to `C:\Libraries\glew`

## Lua

- Download latest Lua binaries [here](http://luabinaries.sourceforge.net/)
- Extract Lua zip
- Move lua folder containing `include` to `C:\Libraries\lua`
- Move `.lib` file into new `lib` folder

# Step 3: Compiling OpenMiner

- Download latest OpenMiner source [here](https://codeload.github.com/Unarelith/OpenMiner/zip/master)
- Extract OpenMiner zip
- Go to the GameKit folder and run these commands:
    - `cmake . -G "Visual Studio 15 2017"`
    - `cmake --build . --config Debug`

# Step 4: Setting PATH environment variable

- Press Windows key and type "env", you should see something like "Edit environment variables", click on that
- On the popup, select "Environment variables..."
- Select "Path" and click "Edit..."
- Add these paths to the variable:
    - `C:\Libraries\glew\bin\Release\Win32`
    - `C:\Libraries\tinyxml2\bin`
- Press "Ok" on all the windows

# Step 5: Running OpenMiner

## Using Visual Studio 2017

- Open `openminer.sln` with Visual Studio 2017
- Right click on `openminer` project, then Properties → Debug → Working Directory → Set to `..`
- Same with `openminer_server`
- Go to solution properties → Common Properties → Startup Project and select Multiple startup projects
- Select `Start` for `openminer` and `openminer_server`
- Reorder the list so that `openminer_server` is the first one, and `openminer` is the second one
- Run the solution

## Using File Explorer

- Copy `server\Debug\openminer_server.exe` to the root of the project and run it
- Copy `client\Debug\openminer.exe` to the root of the project and run it

## Using cmd.exe

- Open two `cmd.exe` in OpenMiner folder
- In the first one, run `server\openminer_server.exe`
- In the second one, run `client\openminer.exe`

## Using PowerShell

- Open two PowerShell in OpenMiner folder
- In the first one, run `.\server\openminer_server.exe`
- In the second one, run `.\client\openminer.exe`