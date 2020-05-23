# Step 1: Installation of required tools

## Git

- Install Git using the [official installer](https://git-scm.com/download/win)
    - During Git installation, make sure to select "commit Unix-style line endings" when prompted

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

# Step 2: OpenMiner compilation

- Open a PowerShell or `cmd.exe`
- Clone the repository using `git clone https://github.com/Unarelith/OpenMiner`
- Go inside OpenMiner folder using `cd OpenMiner`
- Run these commands:
    - `cmake -B build -G "MinGW Makefiles" .`
    - `cmake --build build -j8`

# Step 3: Running OpenMiner

## Using File Explorer

- Copy `build\openminer.exe` to the root of the project and run it

## Using cmd.exe

- Open a `cmd.exe` in OpenMiner folder
- Run `build\openminer.exe`

## Using PowerShell

- Open a PowerShell in OpenMiner folder
- Run `.\build\openminer.exe`

# Troubleshooting

- If you have issues with missing DLLs, they may be in `build` folder, try to move them next to `openminer.exe`
    - Please [open an issue](https://github.com/Unarelith/OpenMiner/issues/new) if you encounter this kind of problem
