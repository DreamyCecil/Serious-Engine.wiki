A simple guide that documents key differences between this fork's `EntitiesMP` & `GameMP` projects and `Entities(MP)` & `Game(MP)` from old Serious Sam SDKs (primarily for TFE 1.05 and TSE 1.05 & 1.07) that may be helpful when porting old mods onto this engine fork.

> All instances of `(CWorld *)_pShell->GetINDEX("pwoCurrentWorld")` are replaced with a direct `_pwoCurrentWorld` pointer that's imported from the engine.
- `EntitiesMP/Brushes/WorldBase.es`
> `CTFileName` is being serialized in streams using `CTStream::WriteFileName()` and `CTStream::ReadFileName()` methods instead of `<<` and `>>` operators because there's no distinction between `CTString` and `CTFileName` classes anymore.
- `EntitiesMP/Common/Common.cpp`
> `ReadFromText_t()` method takes a new third argument to specify whether or not it's supposed to read a filename string for differentiating logic between `CTString` and `CTFileName` classes.
- `GameMP/CompMessage.cpp`
> `strupr()` is replaced with `_strupr()` for consistency with the engine code.
- `GameMP/LoadingHook.cpp`