# Third-party notices

## Inherited source

bbport Native MFG is based on [bbport 0.7](https://github.com/deadinside28/bloodborne_pc/releases/tag/0.7),
preserved at commit 0fc2921c45f8ff3900f6bfa43a299e9a4f532af4 on
**baseline/upstream-0.7**. The upstream copyright, attribution and
GPL-2.0-or-later grant appear in [NOTICE](NOTICE). The GPL v2 text is in
[LICENSE](LICENSE). Individual source files and imported components carry
their applicable terms.

| Component | Source and applicable notices |
| --- | --- |
| shadPS4 | The GPU layer originated from shadPS4, and the inherited online module contains shadPS4 v0.20.0 network code under GPL-2.0-or-later. [GPU attribution](gpu/VENDOR.txt) and [online module attribution](gpu/bbnet20/SHADNET-PORT.md). |
| BBSC, shadp2p and the Hunter's Dream backend | See the [BBSC notice](scripts/bbsc_gameserver/NOTICE.txt), [No Dream For Hunter license](scripts/bbsc_gameserver/LICENSE.NoDreamForHunter) and [online module attribution](gpu/bbnet20/SHADNET-PORT.md) for their respective scopes. The inherited Hunter's Dream backend includes GPL-3.0-or-later code from [droogie/bbhost](https://github.com/droogie/bbhost/tree/566184a74f071166299bb656c4af479e5bbe2771). The combined online library is identified upstream as GPL-3.0-or-later. [GPL v3 text](LICENSES/GPL-3.0-or-later.txt). |
| DLSS bridge | Adapted from [IFreemz's shadPS4 DLSS integration](https://github.com/IFreemz/shadPS4-Bloodborne-DLSS-FSR). Its [MIT license](gpu/dlss_bridge/LICENSE.txt) covers the bridge source. NVIDIA separately licenses the SDK and libraries used by the bridge. |
| AMD FidelityFX and GCN headers | Retain AMD's MIT notices in the relevant files under [GPU shaders](gpu/upscale/shaders/ffx), [GPU third-party source](gpu/third_party) and [FSR capture headers](tools/fsr4cap/ffx). The FSR inspection tools also carry a patch for [dxil-spirv](https://github.com/HansKristian-Work/dxil-spirv). |
| Vendored support libraries and fonts | See the applicable text for [sirit](gpu/third_party/sirit/LICENSE.txt), [SPIRV-Headers](gpu/third_party/sirit/externals/SPIRV-Headers/LICENSE), [half](gpu/third_party/half/LICENSE.txt), [cpp-httplib](gpu/third_party/httplib/LICENSE), [SMAA](gpu/third_party/smaa/LICENSE.txt), [wepoll](gpu/third_party/wepoll/LICENSE) and [DejaVu](gpu/third_party/fonts/LICENSE-DejaVu.txt). |
| Community game patches | The current **patches/Bloodborne.xml** is byte-identical to [bbport 0.7's file](https://github.com/deadinside28/bloodborne_pc/blob/0.7/patches/Bloodborne.xml). Individual patch entries carry their authors' names. [Upstream patch documentation](docs/MODS.md). |

## Submodules and build dependencies

Submodule commits are pinned in the Git tree. Their contents and notices are
obtained from the providers in [.gitmodules](.gitmodules).

| Submodule | Pinned commit | License at that commit |
| --- | --- | --- |
| [FSR-Vulkan](https://github.com/FireBurn/FSR-Vulkan) | c64f093404125e960813f95f1996c14780f0dd69 | [MIT](https://github.com/FireBurn/UniversalScalers-Vulkan/blob/c64f093404125e960813f95f1996c14780f0dd69/LICENSE.txt) |
| [Dear ImGui](https://github.com/ocornut/imgui) | f1cc2ae15e53a861a874c3034aae6798fde194ab | [MIT](https://github.com/ocornut/imgui/blob/f1cc2ae15e53a861a874c3034aae6798fde194ab/LICENSE.txt) |
| [LibAtrac9](https://github.com/Thealexbarney/LibAtrac9) | efca2e3af35562a09a9bb6deed90e45b4b824dc4 | [MIT](https://github.com/Thealexbarney/LibAtrac9/blob/efca2e3af35562a09a9bb6deed90e45b4b824dc4/LICENSE) |

The compiler, Vulkan headers and loader, SDL3, FFmpeg, OpenSSL and other
system packages are obtained separately. [Build environment](shell.nix).
The [GPU CMake configuration](gpu/CMakeLists.txt) can fetch **magic_enum**
v0.9.7 and **miniz** 3.1.2 when system packages are unavailable. Each provider
supplies the terms for its own materials.

## Local proprietary inputs and research materials

- The NGX bridge uses a locally supplied NVIDIA DLSS SDK. The direct executor
  reads version-specific program and coefficient ranges from the local Linux
  release library. NVIDIA provides terms for [310.9.1 Full](https://github.com/NVIDIA/DLSS/blob/v310.9.1/LICENSE.txt)
  and [310.9.16 Lite](https://github.com/NVIDIA/DLSS/blob/v310.9.16/LICENSE.txt).
  The [data provenance record](docs/DATA_PROVENANCE.md) documents the tracked
  execution tables and their outstanding release review.
- The inherited FSR tools can fetch external FSR 4 v07 assets or derive assets
  from locally supplied AMD DLLs. The relevant inputs are described in
  [the asset fetcher](tools/fetch_fsr4_assets.sh) and
  [the FSR capture tools](tools/fsr4cap). Bundled GPU libraries and generated
  model assets are outside this repository's source-only release scope.
- Bloodborne gameplay requires a separately supplied game dump. The [research
  figures](docs/DATA_PROVENANCE.md#figures-and-experiment-records) document
  synthetic tests and annotated gameplay readbacks.

See [Legal disclaimer](DISCLAIMER.md) for the source distribution policy and
the maintainer's contact information.
