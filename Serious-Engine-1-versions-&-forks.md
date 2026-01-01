This is a list of all versions of Serious Engine 1, including official, third-party and user-made forks under each specific version.

Official versions are listed one after another and any forks of the versions are listed underneath specific versions with additional indentation, including official forks that are branching into multiple different versions (such as `1.50` and `b1.50` from `1.07`).

# Development version tree

List of engine versions from the very beginning.

- `itf` - Engine (initially called "S-Cape 3D") used in the initial project called "In The Flesh" around 1996-1998. No publicly available builds.
- `alpha` - Engine used in so-called "Serious Sam Alpha". The only publicly available build using this engine is called "Evaluation version for Croteam_Test" from 2000.
- `internal-010` - Engine used in an early internal version known as "Internal Test 0.10" that was a crucial step in transitioning from the "Alpha" stage to the "TFE" stage.
- `pb1` - Engine used in "Public Test 1". Major changes but still functionally close to the "Alpha" version.
- `pb2` - Engine used in "Public Test 2". Major changes, moving the engine closer to release version of "The First Encounter".
- `pb21` - Engine used in "Public Test 2.1". Very insignificant changes.

# Serious Sam: The First Encounter version tree

List of engine versions evolving from `pb21`. Latest actual version for "The First Encounter" is `1.05fe`.

- `1.00fe` - Official release of "The First Encounter". This version has received extra patches 1.00a, 1.00b & 1.00c with very minor changes.
- `1.02fe` - Small patch for "The First Encounter".
- `1.03fe` - 1.03 patch has never actually been released for "The First Encounter" for unknown reasons.
  - `carnivores` - Engine fork used in "Carnivores: Cityscape" with most changes related to its gameplay mechanics. The only game to ever run on a version that no official Serious Sam game runs on.
- `1.04fe` - Major patch for "The First Encounter".
- `1.05fe` - Major and final patch for "The First Encounter". Includes Direct3D support.

# Serious Sam: The Second Encounter version tree

List of engine versions evolving from `1.05fe`. Latest actual version for "The Second Encounter" is `1.07se`.

- `1.05se` - Official release of "The Second Encounter". Minimal internal changes since "The First Encounter".
- `1.07se` - Major patch for "The Second Encounter". Includes usable models with skeletal animations, new terrain system, updated netcode.
  - `bh03` - Engine fork used in "Bird Hunter 2003".
    - `dh03` - Minor update of the engine used in "Deer Hunter 2003".
  - `1.50` - Engine used in "Serious Sam Xbox" from 2002. Includes finalized skeletal animations, revamped terrain system introduced in 1.07, netcode remade from scratch, updated sound engine and many other changes.
  - `b1.50` - Beta version of a major update for "The Second Encounter" with most 1.50 features backported onto 1.07.

# Third-party version tree

List of third-party engine forks of either `1.50` or `b1.50` (most likely).

- `abz` - Engine fork used in "Alpha Black Zero".
  - `ec` - Minor update of the engine used in "EuroCops".
- `lc` - Engine fork used in "Last Chaos".
- `nf_demo` - Engine fork used in the demo version of "Nitro Family".
  - `nf` - Update of the engine used in "Nitro Family".
- `rakion` - Engine fork used in "Rakion: Chaos Force".

# Official 1.10 version tree

List of engine versions evolving from `1.07se`. Latest actual version for 1.10 is `Croteam-official/Serious-Engine`.

- `1.10` - Semi-official version of the 1.07 engine adapted to modern systems. Developed by a Croteam intern around 2010-2012. No publicly available builds, however the SDK with compiled engine binaries has been distributed directly by the intern on one of the fan forums at the time. Notable for making engine tools (e.g. Serious Editor) work under 64-bit versions of Windows and replacing proprietary GameSpy code with a self-made GameAgent system.
  - `revolution` - Engine used in "Serious Sam: Revolution" developed by Alligator Pit with the same intern as the project lead and later by Croteam. No publicly available SDK. Has many iterations of the engine over the years of updating Revolution. Most notable engine versions are `AP_3381` (last Early Access version from 2016) and `1.03` (latest version from 2020).
  - [`Croteam-official/Serious-Engine`](https://github.com/Croteam-official/Serious-Engine) - Official open-source release of Serious Engine 1. Commonly known as "1.10" instead of the semi-official version that it initially evolved from.

# 1.10 forks

List of notable forks of `Croteam-official/Serious-Engine`.

- [`aarcangeli/Serious-Sam-Android`](https://github.com/aarcangeli/Serious-Sam-Android) - Abandoned fork that makes the engine compatible with Android.
  - [`Skyrimus/Serious-Sam-Android`](https://github.com/Skyrimus/Serious-Sam-Android) - Source ports of "The First Encounter" and "The Second Encounter" that run on Android.
    > *This fork is most notable for having newer releases with more features.*
- [`DreamyCecil/Serious-Engine`](https://github.com/DreamyCecil/Serious-Engine) - Countless of quality-of-life improvements in the base engine code; Linux support; x64 platform support; many new and restored features thanks to SDL and OpenAL.
- [`icculus/Serious-Engine`](https://github.com/icculus/Serious-Engine) - Fork that makes the engine compatible with Linux operating systems.
  > *This fork is most notable for laying groundwork for cross-platform support and implementing Simple DirectMedia Layer into the engine's ecosystem.*
  - [`fgsfdsfgs/Serious-Engine`](https://github.com/fgsfdsfgs/Serious-Engine) - Source ports of "The First Encounter" and "The Second Encounter" that run on Nintendo Switch and PlayStation Vita.
  - [`ptitSeb/Serious-Engine`](https://github.com/ptitSeb/Serious-Engine) - Fork that ports the engine to OpenPandora and also improves Linux support.
- [`SeriousAlexej/Serious-Engine`](https://github.com/SeriousAlexej/Serious-Engine) - Fork that improves editing tools that are compatible with files used primarily by 1.07 engine.
- [`sultim-t/Serious-Engine-Vk`](https://github.com/sultim-t/Serious-Engine-Vk) - Fork that includes support for Vulkan rendering API.
  - [`sultim-t/Serious-Engine-RT`](https://github.com/sultim-t/Serious-Engine-RT) - Unofficial source port of "The First Encounter" that introduces rendering using ray tracing technology.
    > *This fork is most notable for completely rewriting rendering pipeline of the engine that relies heavily on modern graphics cards, which has never been done before.*
- [`TwilightWingsStudio/SSE-Legacy`](https://github.com/TwilightWingsStudio/SSE-Legacy) - Obsolete fork used in an unofficial project called "Serious Sam Evolution (Legacy Version)".
  > *This fork is most notable for implementing interesting features and ideas that could be backported into a mod for TSE 1.07.*
- [`TwilightWingsStudio/SSE`](https://gitlab.com/TwilightWingsStudio/SSE/SuperProject) - Abandoned source port of "The Second Encounter" called "Serious Sam Evolution". Supports 64-bit Windows operating systems and includes limited support for resources from games on various versions of 1.50 engine.
  > *This fork is most notable for implemeting a lot of interesting, experimental and quality-of-life features, albeit heavily untested and unfinished.*