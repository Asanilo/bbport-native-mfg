# Reproducing the Native MFG execution profiles

The checked-in profiles let readers reproduce the numerical execution tables
used by the Full and Lite executors. The normalized captures are inputs to
these commands. See [data provenance](../../../docs/DATA_PROVENANCE.md) for
the raw observations that informed them and the scope of the existing checks.

## Verify both output geometry tables

From the root of a fresh checkout, use Python 3.9 or later. These checks use
the checked-in captures and 1080p templates, so they can run without a GPU,
game data, the NVIDIA SDK or initialized Git submodules.

```sh
profile_dir=tools/dlssg_stage_probe/profile
executor_dir=gpu/upscale/native_mfg

python3 "$profile_dir/emit_geometry.py" \
  "$profile_dir/extent_geometry.json.gz" \
  "$executor_dir/profile1080.generated.hpp" \
  --check "$executor_dir/extent_geometry.generated.hpp"

python3 "$profile_dir/emit_geometry.py" \
  "$profile_dir/extent_lite_geometry.json.gz" \
  "$executor_dir/profile_lite1080.generated.hpp" \
  --lite --check "$executor_dir/extent_lite_geometry.generated.hpp"
```

The emitter verifies the normalized capture and template hashes, then
compares the generated C++ tables byte for byte. Each table covers 36 output
sizes and selects the appropriate allocations, grids and argument overrides.
The executor also computes live depth and motion arguments from the frame's
texture extents.

## Rebuild both 1080p execution profiles

Use **Bash** and set the two variables below to the feature libraries from
the corresponding [NVIDIA Linux releases](../../../docs/DATA_PROVENANCE.md#local-inputs-and-generated-files).
The generator uses Python's standard library. These are CPU-only checks.

```bash
set -o pipefail
profile_dir=tools/dlssg_stage_probe/profile
executor_dir=gpu/upscale/native_mfg
DLSSG_FULL_LIBRARY=/path/to/libnvidia-ngx-dlssg.so.310.9.1
DLSSG_LITE_LIBRARY=/path/to/libnvidia-ngx-dlssg.so.310.9.16

python3 "$profile_dir/rebuild.py" "$DLSSG_FULL_LIBRARY" \
  | cmp - "$executor_dir/profile1080.generated.hpp"

python3 "$profile_dir/rebuild.py" "$DLSSG_LITE_LIBRARY" --lite \
  | cmp - "$executor_dir/profile_lite1080.generated.hpp"
```

The generator verifies the local SDK library and the program and coefficient
ranges it references. It uses the recorded stock reset and first two steady
frames to form the pair and phase schedules. The project assigns the blending
weights a separate image so multiple phases can reuse the same endpoint
motion. A successful comparison verifies the tables consumed by the executor.
Recreating the original observations is a separate experiment requiring the
original capture setup.

## Run frame-generation experiments

The [historical offscreen probe](../../../docs/DLSS_FRAME_GENERATION.md#direct-multi-output-on-the-rtx-4060-laptop)
exercises the pinned Full model's motion and blending stages on synthetic
inputs. Its launcher currently depends on a Vulkan test header from the
original project's history. The [main README](../../../README.md#build-and-run)
describes the separate, integrated game path. Use the
[historical experiment log](../../../docs/DLSS_FRAME_GENERATION.md) for exact
driver, model, resolution, phase and measurement conditions.
