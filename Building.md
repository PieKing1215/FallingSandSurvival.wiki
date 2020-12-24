# Building (WIP)

This page is for people who want to build FallingSandSurvival from the source code themselves.<br>
[Automatic builds for Windows x64 and Linux x64 can be found here.](https://github.com/PieKing1215/FallingSandSurvival/actions?query=workflow%3A%22AutoBuild+-+dev%22+branch%3Adev+is%3Asuccess)

If these steps don't work for you, please [open an issue](https://github.com/PieKing1215/FallingSandSurvival/issues/new?assignees=&labels=setup&template=setup-problem.md&title=).

***

## Windows
#### Setup
`sh setup.sh`<br>

#### Prepare build files
`cmake -B build -G "Visual Studio 15 2017 Win64"`<br>

#### Run build
`cd build/`<br>
`cmake --build . --config Release`<br>

#### Post-build
The exe should be located at `{repo root}/{PLATFORM}/{CONFIG}/FallingSandSurvival.exe` (for example, `{repo root}/x64/Release/FallingSandSurvival.exe`).<br>
In order to run it, you will need to copy the `assets/`, `data/`, and `gamedir/` folders (found at `{repo root}/FallingSandSurvival/`) next to the exe, as well as the needed `.dlls`, which can be found at `{repo root}/FallingSandSurvival/lib/bin/{PLATFORM}/`

***

## Linux
#### Setup
`sh setup.sh`<br>
#### Install extra system deps that conan can't install<br>See: https://github.com/bincrafters/community/projects/37
`sudo apt-get install -y libgl-dev xorg-dev libx11-xcb-dev libxcb-render0-dev libxcb-render-util0-dev libxcb-xkb-dev libxcb-icccm4-dev libxcb-image0-dev libxcb-keysyms1-dev libxcb-randr0-dev libxcb-shape0-dev libxcb-sync-dev libxcb-xfixes0-dev libxcb-xinerama0-dev libjack-jackd2-0 libjack-jackd2-dev`

#### Prepare build files
`cd build/`<br>
`cmake ..`<br>

#### Run build
`cmake --build . --config Release`
#### OR instead you can do this to have it run on 4 threads (or however many you want)
`cmake --build . --config Release -- -j 4`

#### Post-build
The binary file should be located at `{repo root}/build/FallingSandSurvival/FallingSandSurvival`.<br>
In order to run it, you will need to copy the `assets/`, `data/`, and `gamedir/` folders (found at `{repo root}/FallingSandSurvival/`) next to the binary.

The binary is set up so it should automatically find the needed `.so` files in the dev environment, but if not they can be found at `{repo root}/FallingSandSurvival/lib/FMOD/lib/{PLATFORM}/` and `{repo root}/FallingSandSurvival/lib/FMOD_studio/lib/{PLATFORM}/`, and should be placed in a folder called "lib" next to the binary.