A simple guide that documents key differences between this fork's `EntitiesMP` & `GameMP` projects and `Entities`/`EntitiesMP` & `Game`/`GameMP` projects from old Serious Sam SDKs (primarily for TFE and TSE on engine versions 1.05 & 1.07) that may be helpful when porting old mods onto this engine fork.

# Important differences

> All `#include` directives have the same casing as full paths to the files in case the sources are located in a file system with case-sensitive paths.
- As many files as you can find

> All instances of `(CWorld *)_pShell->GetINDEX("pwoCurrentWorld")` are replaced with a direct `_pwoCurrentWorld` pointer that's imported from the engine.
- `EntitiesMP/Brushes/WorldBase.es`

> `CTFileName` is being serialized in streams using `CTStream::WriteFileName()` and `CTStream::ReadFileName()` methods instead of `<<` and `>>` operators because there's no distinction between `CTString` and `CTFileName` classes anymore.
- `EntitiesMP/Common/Common.cpp`

> `CPlayer::m_tmInvisibility` and `CPlayer::m_tmInvisibilityMax` are accessed as `const FLOAT *` instead of `TIME *` to retrieve powerup timers in arrays.
- `EntitiesMP/Common/HUD.cpp`

> `ReadFromText_t()` method takes a new third argument to specify whether or not it's supposed to read a filename string for differentiating logic between `CTString` and `CTFileName` classes.
- `GameMP/CompMessage.cpp`

> `CTString::Data()` and `CTString::ConstData()` methods are used instead of `CTString::str_String` or implicit conversions `CTString` -> `char *`/`const char *` (if even applicable).
- As many files as you can find
- Easily replaceable by doing "Replace all" on all files with `ConstData()` -> `str_String` and then `Data()` -> `str_String` (case sensitive).

> Windows-specific `MSG` structs are replaced with cross-platform `OS::SE1Event`.  
> Windows-specific virtual key constants that start with `VK_` are replaced with cross-platform key constants that start with `SE1K_`.
- `GameMP/Computer.cpp`
- `GameMP/Console.cpp`
- `GameMP/Game.h`
- `GameMP/Interface.cpp` (old SDK: `GameMP/WEDInterface.cpp`)
- `GameMP/LoadingHook.cpp`

> The game now directly links the `GameMP` library. It uses the exported `_pGame` pointer instead of managing its own via dynamically created `CGame` class using `GAME_Create()` method.
- `GameMP/Game.cpp`
- `GameMP/Game.h`

# Less important differences

> `strupr()` is replaced with `_strupr()` for consistency with the engine code.
- `GameMP/LoadingHook.cpp`

> All instances of `ByteSwap()` are replaced with `ByteSwap32()`.
- `EntitiesMP/Common/Particles.cpp`

> `CShader::GetDesc()` method is being used for returning a reference to `ShaderDesc` class instead of filling a local variable using `CShader::GetShaderDesc()`.
- `EntitiesMP/GruntSka.es`

> `#if SE1_WIN` and `#if SE1_UNIX` (and similar) preprocessor checks are being used instead of `#ifdef _MSC_VER` and `#ifdef PLATFORM_UNIX` (and similar) for determining the current platform.
- `EntitiesMP/StdH/StdH.h`
- `GameMP/StdAfx.h`

> Instances of `__declspec(dllexport)` and `__declspec(dllimport)` (and all of their variations) have been replaced with cross-platform `SE1_API_EXPORT` and `SE1_API_IMPORT` macros.
- `EntitiesMP/StdH/StdH.h`
- `GameGUIMP/GameGUI.cpp`
- `GameGUIMP/GameGUI.h`
- `GameMP/CompModels.cpp`
- `GameMP/Game.cpp`
- `GameMP/StdAfx.h`