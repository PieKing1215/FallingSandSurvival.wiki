# Building (WIP)

This page is for people who want to build FallingSandSurvival from the source code themselves.<br>
[Automatic builds for Windows x64 and Linux x64 can be found here.](https://github.com/PieKing1215/FallingSandSurvival/actions?query=workflow%3A%22AutoBuild+-+dev%22+branch%3Adev+is%3Asuccess)

**WARNING: the build system seems to just break on its own over time, it's pretty likely it has broken since I last updated this.**

If these steps don't work for you, please [open an issue](https://github.com/PieKing1215/FallingSandSurvival/issues/new?assignees=&labels=setup&template=setup-problem.md&title=).

***

## Windows (Visual Studio 2019)
<details>
  <summary><i>(click to expand)</i></summary>
<br>

For this guide, I'm using Git Bash for Windows: https://gitforwindows.org<br>
You will need to run bash files so either use that or figure out some other way.

You also need to install CMake in order for Conan to set up the libraries:<br>
 https://cmake.org/download/<br>
 **MAKE SURE TO CHECK "Add CMake to system path" IN THE INSTALLER**<br>
 Also note that if you install CMake while Visual Studio is open, you have to restart Visual Studio for it to see CMake.

You will also need Visual Studio (Community) 2019.<br>
2017 should probably also work.

### Setup
First, clone the repo:<br>
`git clone https://github.com/PieKing1215/FallingSandSurvival.git`

CD into the directory where it was cloned and switch to the branch that you want.<br>
 Use 'dev' for the active development version.<br>
 Use 'master' for the latest stable version (note: as of now, there is no stable version so you should use 'dev').<br>
`cd FallingSandSurvival/`<br>
`git checkout dev`

Run the setup script, which will guide you through setting up the required and optional tools+libraries:<br>
`sh setup.sh`<br>

### Project
Install the Conan Extension for Visual Studio:<br>
https://marketplace.visualstudio.com/items?itemName=conan-io.conan-vs-extension

Open the .sln in Visual Studio 2019.

Right click on the solution and click "Retarget solution"<br>
This will open a popup with a dropdown, where you should select the version you have installed and click "OK"<br>

Right click on the project and click "Properties"<br>
In the top right, click "Configuration Manager"<br>
Set the "Active solution configuration":<br>
  "Debug" allows the use of Visual Studio's debugging tools, but disables some compiler optimizations<br>
  "Release" has full compiler optimization, but debugging tools don't work as well.<br>
Set the "Active solution platform":<br>
  "x64" builds a 64-bit executable (you should use x64 by default)<br>
  "x86" builds a 32-bit executable

### Run Conan
Right click the project and click "Install (Current Project)" (should be the first thing in the right-click menu).<br>
 If you don't have this option, then you didn't install the Conan Extension for Visual Studio like I said before: https://marketplace.visualstudio.com/items?itemName=conan-io.conan-vs-extension
  
This will build/install all of the Conan libraries (this may take 5+ minutes).<br>
(You can monitor its progress by clicking on the "Output" tab on the bottom and switching "Show output from:" to "Conan")<br>
  If you don't have the "Output" window visible, open it in View->Output (Ctrl+Alt+O by default)
  
When it's done, there should be a line (bottom or second to bottom) that says something like:<br>
`[Conan.VisualStudio] Conan has succsessfully installed configuration 'Architecture: ###, build type: #####, ...`

Note that if you change the active configuration (Debug/Release, x86/x64), you will need to re-run Conan.

### Run build
Right click the project and click "Build" to build the project (it should succeed).<br>
(You can monitor its progress by clicking on the "Output" tab on the bottom and switching "Show output from:" to "Build")<br>
  If you don't have the "Output" window visible, open it in View->Output (Ctrl+Alt+O by default)

### Run game
Once the build succeeds, in the top toolbar click "Debug" -> "Start Debugging" (F5 by default) to run the program.
</details>

***

## Windows (cmake)
<details>
  <summary><i>(click to expand)</i></summary>
<br>

For this guide, I'm using Git Bash for Windows: https://gitforwindows.org<br>
You will need to run bash files so either use that or figure out some other way.

You also need to install CMake in order for Conan to set up the libraries:<br>
 https://cmake.org/download/<br>
 **MAKE SURE TO CHECK "Add CMake to system path" IN THE INSTALLER**<br>

### Setup
`sh setup.sh`<br>

### Prepare build files
`cmake -B build -G "Visual Studio 15 2017 Win64"`<br>

### Run build
`cd build/`<br>
`cmake --build . --config Release`<br>

### Post-build
The exe should be located at `{repo root}/{PLATFORM}/{CONFIG}/FallingSandSurvival.exe` (for example, `{repo root}/x64/Release/FallingSandSurvival.exe`).<br>
In order to run it, you will need to copy the `assets/`, `data/`, and `gamedir/` folders (found at `{repo root}/FallingSandSurvival/`) next to the exe, as well as the needed `.dlls`, which can be found at `{repo root}/FallingSandSurvival/lib/bin/{PLATFORM}/`
</details>

***

## Linux (cmake)
<details>
  <summary><i>(click to expand)</i></summary>

### Setup
`sh setup.sh`<br>
### Install extra system deps that conan can't install
(See: https://github.com/bincrafters/community/projects/37)

`sudo apt-get install -y libgl-dev xorg-dev libx11-xcb-dev libxcb-render0-dev libxcb-render-util0-dev libxcb-xkb-dev libxcb-icccm4-dev libxcb-image0-dev libxcb-keysyms1-dev libxcb-randr0-dev libxcb-shape0-dev libxcb-sync-dev libxcb-xfixes0-dev libxcb-xinerama0-dev libjack-jackd2-0 libjack-jackd2-dev`

### Prepare build files
`cd build/`<br>
`cmake ..`<br>

### Run build
`cmake --build . --config Release`<br>
OR instead you can do this to have it run on 4 threads (or however many you want):<br>
`cmake --build . --config Release -- -j 4`

### Post-build
The binary file should be located at `{repo root}/build/FallingSandSurvival/FallingSandSurvival`.<br>
In order to run it, you will need to copy the `assets/`, `data/`, and `gamedir/` folders (found at `{repo root}/FallingSandSurvival/`) next to the binary.

The binary is set up so it should automatically find the needed `.so` files in the dev environment, but if not they can be found at `{repo root}/FallingSandSurvival/lib/FMOD/lib/{PLATFORM}/` and `{repo root}/FallingSandSurvival/lib/FMOD_studio/lib/{PLATFORM}/`, and should be placed in a folder called "lib" next to the binary.
</details>