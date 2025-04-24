A list of features that differentiate this fork from classic Serious Sam games ([TFE](https://store.steampowered.com/app/41050/Serious_Sam_Classic_The_First_Encounter/), [TSE](https://store.steampowered.com/app/41060/Serious_Sam_Classic_The_Second_Encounter/)) and the open-source release of Serious Engine 1 ([repository](https://github.com/Croteam-official/Serious-Engine)).

A more thorough breakdown of every single change in the source code can be found under every snapshot here:  
https://github.com/DreamyCecil/Serious-Engine/releases

# New features

## Platform support
- **Linux support** - can be built under Linux-based operating systems using GCC.
- **Native 64-bit support** - can be built exclusively under 64-bit versions of Windows and Linux-based operating systems in addition to 32-bit versions.
- **Static building** - ability to build engine sources with static linking, resulting in single executable files under the `Bin/` directory.
- **Visual Studio 2010 support** - the oldest supported IDE for Windows platforms.

## Widescreen support
- Proper support of non-4:3 resolutions.
- Fixed vertical FOV across every resolution.
- List of new resolutions in video options of the game.

## Other source code changes
- Ability to toggle many global features via a common header with macro switches.
  - Native [SDL3](https://www.libsdl.org/) support and access under every platform.
  - Optional [OpenAL Soft](https://www.openal-soft.org/) support under every platform instead of obsolete WaveOut and DirectSound.
  - Optional [GLEW](https://glew.sourceforge.net/) support instead of direct OpenGL access (currently only under Windows).
- Countless bug fixes.

## Miscellaneous features
- All crash dumps and logs are stored under `Temp/CrashReports/` and `Temp/Logs/` subdirectories respectively instead of the root game directory. 
- All user data is stored under the `UserData/` subdirectory instead of being spread out across multiple directories.
- Game mounting.
  - Ability to mount content of installed classics builds (TFE, TSE) without the need to copy their files.
  - Ability to mount extra content in a form of GRO packages from any folder on disk.
- Reworked timer logic that now relies on integer-based ticks instead of seconds as float values for all kinds of time-based tasks (bye-bye, slowdown bug!).
- Improved game controller support.
- Multi-mice support that distinguishes input from different mouse devices per local player in split screen.
- Optional DarkPlaces master server (dpmaster) support instead of GameSpy emulation.
- Restored EAX reverb effects via cross-platform support of [OpenAL Soft](https://www.openal-soft.org/).

# Currently unsupported
- Cross-platform play between Windows and Linux.
- Ability to launch unmodified levels from games other than **Serious Sam: The Second Encounter**.
- Direct3D graphics in 64-bit builds.
- 3D audio and/or HRTF via OpenAL.
- Compilation using [Clang](https://clang.llvm.org/).
- Compilation under Windows using CMake project files.