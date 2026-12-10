# bbport Native MFG

Native DLSS Frame Generation research on Linux, built on the Vulkan renderer
in [bbport 0.7](https://github.com/deadinside28/bloodborne_pc/releases/tag/0.7).
The project uses Bloodborne 1.09 as its integration and measurement workload.
The experimental path was tested on a GeForce RTX 4060 Laptop GPU.

The project retains the upstream history in `baseline/upstream-0.7`. See the
[upstream manual](https://github.com/deadinside28/bloodborne_pc/blob/0.7/README.md)
for the base port's general features and the [inherited Russian manual](README.ru.md)
for bbport 0.7.

## What runs natively

At 2×, bbport uses NVIDIA's stock NGX path. At fixed 3×–6×, the experimental
Linux path dispatches the locally supplied NVIDIA programs through Vulkan NVX.
The pair network prepares the two rendered endpoints once. The phase work
then generates each intermediate directly at its requested time. The renderer
supplies motion, depth, camera matrices and the HUD-less image when available.
Changing the output or render resolution recreates the generation context.

| Model | Local Linux release library | Shared launches per pair | Extra launches per generated image |
| --- | --- | ---: | ---: |
| Lite, the preferred model | `libnvidia-ngx-dlssg.so.310.9.16` | 42 | 3 |
| Full | `libnvidia-ngx-dlssg.so.310.9.1` | 42 | 35 |

At 6×, the profiled schedules use 57 and 217 launches per pair respectively.
Those are launch counts. GPU timings depend on the model, the rest of the
frame and the queue. NVIDIA supplies both models. This fork implements the
native dispatch, shared pair work, phase scheduling and resource lifetimes
within bbport's renderer.

## Build and run

Use Linux x86-64 and a Vulkan 1.3 driver with NVIDIA NVX support. The direct
path requires OpenSSL 3 or newer and Vulkan headers with at least
`VK_NVX_binary_import` revision 2 and `VK_NVX_image_view_handle` revision 3.
It checks for kernel dispatch,
64-bit image-view handles, `shaderStorageImageWriteWithoutFormat` and the
pinned FG library at runtime. The historical gameplay tests used NVIDIA
driver 620.70.06.

The three Git submodules are FSR-Vulkan, Dear ImGui and LibAtrac9. Build with
GCC or Clang, CMake, Ninja, Python 3 and the system packages listed in
[`shell.nix`](shell.nix), including SDL3, Vulkan and FFmpeg. CMake may fetch
`magic_enum` and `miniz` when system copies are unavailable. Optional online
features have additional dependencies listed in the same file.

For a local DLSS build, obtain the matching [NVIDIA DLSS SDK](https://github.com/NVIDIA/DLSS/releases)
and point `DLSS_SDK_ROOT` to the SDK root. The build compiles the NGX bridge and
copies the SDK runtime libraries into `out/`. Gameplay requires your own
Bloodborne 1.09 dump.

```sh
git clone --recurse-submodules https://github.com/Asanilo/bbport-native-mfg.git
cd bbport-native-mfg
DLSS_SDK_ROOT=/path/to/DLSS bash build.sh
BB_GAME_DIR=/path/to/Bloodborne BB_UPSCALER=dlss BB_FRAME_GEN=dlss \
  BB_DLSSG_DIRECT=1 BB_FRAME_GEN_MULTIPLIER=3 bash run.sh
```

Use `BB_DLSSG_LITE=0` with the matching Full library. For Lite, use the
310.9.16 SDK and keep a single FG library in NGX's search paths so that 2×
and direct generation select the intended release. The draw queue is the
default. `BB_DLSSG_ASYNC=1` requests a dedicated compute queue. The overlay
(Insert or L3+R3) can switch multipliers and resolution. Direct generation
uses the profiled output sizes, with stock NGX available as a fallback for
unprofiled outputs. [Environment variables](docs/ENVIRONMENT.md)

## Historical measurements

RTX 4060 Laptop, 1080p DLSS Quality in Iosefka's Clinic. The stock NGX 2×
Default/Lite test changed the model within one process. Lite 3× and 6× were
measured in the same gameplay session. Full 6× was measured in a separate
session with different desktop compositor load.

| Mode | Rendered frames/s | Presenter images/s | GPU time in NGX Evaluate |
| --- | ---: | ---: | ---: |
| Stock NGX Default 2× | 66.62 | — | 2.77 ms |
| Stock NGX Lite 2× | 72.45 | — | 1.74 ms |
| Direct Lite 3× | 73.61 | 220.77 | — |
| Direct Lite 6× | 69.88 | 419.27 | — |
| Direct Full 6× | 46.02 | 276.08 | — |

Rendered frames are the game's source frames. Presenter images include the
generated outputs. The table contains no physical display scanout or
input-to-photon latency measurements. The [experiment log](docs/DLSS_FRAME_GENERATION.md)
records an earlier stock DLSS-G/FSR 3.1 comparison and the conditions for
each run. It also records an unresolved Lite 6× device loss (Xid 31).

In the synthetic moving-stripe fixture, the direct Lite midpoint matched the
stock Lite RGBA readback, and the tested intermediate phases were distinct
and ordered. The document records the exact inputs, resolutions and phase
checks. [Motion and readback results](docs/DLSS_FRAME_GENERATION.md)

## Research tools

- [Native executor](gpu/upscale/native_mfg) contains the Vulkan path and the
  Full and Lite execution tables.
- The [profile reproduction guide](tools/dlssg_stage_probe/profile/README.md)
  shows how to verify both geometry tables from a fresh checkout and rebuild
  the Full and Lite execution tables with the matching local NVIDIA libraries.
- The [historical offscreen probe](tools/dlssg_stage_probe/run.sh) used synthetic
  inputs. Running the script currently requires a Vulkan test header from
  the original research repository's history.

## Credits and licensing

The bbport code is GPL-2.0-or-later as stated in [NOTICE](NOTICE), with the
GPL v2 text in [LICENSE](LICENSE). The MIT-licensed
[DLSS bridge](gpu/dlss_bridge/LICENSE.txt) is based on
[IFreemz's integration](https://github.com/IFreemz/shadPS4-Bloodborne-DLSS-FSR).
The inherited online module includes GPL-3.0-or-later code. Third-party
components retain their own notices. [Upstream contributors](docs/CONTRIBUTORS_0.7.md)
· [shadPS4 and other upstream credits](NOTICE)

NVIDIA supplies the DLSS models and runtime under its own
[RTX SDK terms](https://github.com/NVIDIA/DLSS/blob/v310.9.16/LICENSE.txt).
The programs and model parameters are read from the local SDK. The planned
release is source-only. See the [data provenance audit](docs/DATA_PROVENANCE.md)
for the execution tables and their release review, [third-party notices](THIRD_PARTY_NOTICES.md)
for dependency terms and the [legal disclaimer](DISCLAIMER.md) for the
distribution policy.
