# Native MFG data provenance

This record covers the four compressed profiles and four generated headers in
the migrated Native MFG implementation at af1182ca. The archive inspection
found typed launch arguments, Vulkan resource descriptions, scalar values and
references to byte ranges in the local SDK. It found no GPU program binaries,
model coefficient arrays or game data in the eight audited files.

The intended source release keeps the independent Vulkan executor, normalized
execution contracts, generated tables, shared pair computation and direct
multi-phase scheduling together. Readers use their own matching SDK library
for the GPU programs and model parameters. The complete research history
remains private while the maintainer decides what to publish.

## Local inputs and generated files

The reference input is NVIDIA's Linux x86-64 release library. The execution
profile generator checks the complete library against the following SHA-256
values. At runtime, the native executor verifies every program and coefficient
slice it reads before using it.

| Model | Reference library | Expected SHA-256 |
| --- | --- | --- |
| Full | [310.9.1](https://github.com/NVIDIA/DLSS/releases/tag/v310.9.1), libnvidia-ngx-dlssg.so.310.9.1 | aef4c911831b0381a6afa0164b743138e8571822646b6a422e810a035ad678e |
| Lite | [310.9.16](https://github.com/NVIDIA/DLSS/releases/tag/v310.9.16), libnvidia-ngx-dlssg.so.310.9.16 | 574839cae01c835de4d5845c36ca9cf75361f8160bd52397142c36a24e29e6f7 |

Archive hashes below identify the **decompressed JSON bytes**. The generated
hashes identify the exact checked-in C++ headers.

| Archive under [profile/](../tools/dlssg_stage_probe/profile) | JSON SHA-256 | Header under [native_mfg/](../gpu/upscale/native_mfg) | Header SHA-256 |
| --- | --- | --- | --- |
| contract1080.json.gz | 878b92d2f4acbb968f8740733622025401627cacacc4827ad2ddb4558dab22d5 | profile1080.generated.hpp | 91756ce85e95b6dc17e90e490c4658f27a46725801a70beb4e285f23a6133cf3 |
| contract_lite1080.json.gz | dde151774e8093f952d254e16fc8ccdce7bc348088be27b4069ff73ee86b132b | profile_lite1080.generated.hpp | 97b9a772b4d3c6ca595d776b46d5c4a33eefbc4fc599b486b5998eaa5ba289cc |
| extent_geometry.json.gz | 00030f8dc087ecab58d24b6b97c7f66b8e3b4b3604475a0024775071e7f8d5cd | extent_geometry.generated.hpp | c5edd2b68a16093a0aede260397df5987bb17ca8c6b6391788dd72faaafc20ac |
| extent_lite_geometry.json.gz | 62428239a16d3e71eddb2f5b6aece3bc5a5365a313fde7abf1cc72861532b423 | extent_lite_geometry.generated.hpp | 5e4a63539e3d5d2f1eaf3aff3777ed44acea2a38c098e21336b5b7dc775637ab |

The Full fixed profile dates to 3b49926. The Full size table followed in
be123c6. The Lite profile and size table were introduced in 9f241b3. The
fixed profiles describe a synthetic 1080p Quality reset and two steady
source frames observed with stock NGX. Each size table records 45
observations mapped to 36 output sizes and four groups of launch variants.
The archive records carry hashes of the source traces. The underlying
stdout logs, full parameter manifests and original trace-to-table
normalization inputs are outside this checkout, so the audit starts from
the checked-in normalized records. It cannot independently authenticate
each pre-normalization observation.

## Fixed 1080p profiles

| JSON field or record | Source and representation | Generated form or use |
| --- | --- | --- |
| **version**, **provenance**, **high_water** | Schema version, source-frame indices, reference commit or SHA-256 values for the capture, library or parameter manifests, and the highest recorded resource IDs. | The generator checks the schema and extends its own symbolic IDs when allocating a separate blending image. |
| **allocations.B**, **allocations.I** | Observed buffer size and usage, or image extent, format and usage. The image role maps the captured allocation to a bbport input, output or internal image. | Allocation metadata in **BufferSpec** and **ImageSpec**. |
| **bindings** | Symbolic buffer and image references. Buffer records carry offsets, sizes and usage. Image records carry view/sampler state such as format, swizzle, filters, addressing, LOD and descriptor width. The **bits** field is the recorded 64-bit handle width. | **TextureSpec** and symbolic bind targets. The driver supplies actual addresses and image-view descriptors when the executor runs. |
| **frames / GRAPH** launch metadata | Kernel name, program hash, grid and block dimensions, shared-memory size and argument span from the stock stream. | **Dispatch** entries and reset/pair/phase sequences. Names and positions also inform the executor's application-facing binding code. |
| **frames / GRAPH** typed arguments | **p** tokens identify a symbolic resource or a null binding. **i**, **f** and **b** are 32-bit integers, single-precision floats and byte values. The generator also accepts 16-bit **h** fields. The checked-in captures contain no **h** entries. Field positions and widths are cross-checked by the normal generator against local CUDA metadata. For packed structures, the individual observed ranges are informed by typed PTX loads, as documented in the generator. | **Argument** entries holding a byte offset, kind, width, resource and **bits**. For scalars, **bits** is the captured integer or an IEEE-754 encoding of the decimal field. For an address it is the byte offset from a local buffer. Descriptors and some other arguments are resolved from the runtime frame. |
| **frames / MOVE** copies, fills and clears | Copy events give staging and destination IDs, byte offsets and lengths. The repeated fill uses the observed 32-bit sentinel 0x7fffffff. The recorded image clears use four channels whose float encodings represent 0, 0.5 or 1. | **BufferFill** and **ImageClear** produce fixed initialization commands. Copy events link coefficient references to buffers. |
| **modules** | SHA-256 keys with offsets and lengths of matching program slices in the local SDK. The observed entry names and local ELF/CUDA metadata identify program entry points and argument layout. | **ProgramSpec** stores the name, slice reference and digest. The driver receives the verified local bytes when the executor creates a module. |
| **weights** | Stage number, program identity and per-binding offset, length and SHA-256 for coefficient slices in the local SDK. The capture links those slices to upload operations. | **BufferSpec.initial_data** is a **Source** reference (offset, size, hash). At initialization the executor reads, hashes and uploads those bytes from the local library. |

Full contains 1,246 integer, 171 float and 26 byte scalar observations. Lite
contains 551 integer, 177 float and 30 byte observations. Each model records
eight distinct float values. Some slots can be identified from code, including
motion-guide scaling and the stock 0.5 midpoint. The executor writes the live
camera fields and computes each requested phase as its index divided by the
number of output intervals. Other fixed float values and individual integer
slots remain identified by their recorded type and ABI position. Their exact
model-side meanings were not independently established. The counts include
repeated observations across dispatches and frames.

Full records 67 coefficient destination ranges and Lite records 17. The
generated headers contain their range references only. The generated schedules
also apply the fork's own rule for storing blend weights separately from the
shared motion image. NVIDIA's model behavior and numerical code come from the
model selected on the user's machine.

## Resolution tables

| JSON field | Source and representation |
| --- | --- |
| **version**, **sdk_sha256**, **template_sha256** | Normalized table version, expected stock SDK digest and digest of the corresponding generated 1080p template. |
| **observations** | Output dimensions, two recorded input/guide extent pairs and a source-trace SHA-256 for each observation. Both extent pairs agree within each checked-in row. |
| **buffers**, **images**, **grids** | Maps from symbolic buffer or image IDs or dispatch indices to shared columns for allocation sizes, image extents or dispatch-grid axes. |
| **arguments** | Dispatch index, ABI byte offset and output-value column. The executor writes each selected value as a 32-bit word. Some columns share storage with dimensions or grids. Other columns encode scalar arguments, including values whose full model-side semantics remain unresolved. |
| **launch_variants** | Lists of symbolic buffer rebindings, skipped dispatch indices and texture rebindings for particular observed layouts. |
| **outputs** | Width, height, launch-variant index and one row of numeric values. All 119 Full columns and 83 Lite columns are referenced by the tables. |

The Full and Lite tables contain 398 and 255 argument mappings respectively.
Their scalar columns come from the observed size-specific layouts. The
executor adds its own live geometry and binding updates when it records
a launch. The [profile tools](../tools/dlssg_stage_probe/profile/README.md)
describe how the normalized rows are emitted and checked.

## Figures and experiment records

| File or material | Origin and handling |
| --- | --- |
| [Synthetic motion figure](figures/dlssg-ada-thirds.png) | Visualization of synthetic stripe endpoints and GPU readbacks at intermediate phases. The pattern is project-authored. NVIDIA's local execution contributes the measured output. |
| [Clinic motion figure](figures/dlssg-direct-clinic.png) | Cropped presenter readbacks of two real frames and two generated phases in Bloodborne. The image labels and position measurements were prepared for the research write-up. Copyright in the underlying gameplay imagery remains with its respective rights holders. |
| [Experiment log](DLSS_FRAME_GENERATION.md) | Historical measurements and observations. Several sections record investigations beyond the two pinned retail-release runs, including observations using a development SDK. The published-source decision should account for those sections as well as the numerical tables. |
| Locally generated shader caches, raw trace output and test scratch files | Study inputs or byproducts kept outside the source-only release. The inherited shader recipe workflow describes its separate dependency on the user's game files. [Shader recipe format](shader_recipes.md). |

## Reproduction and planned source release

The audit decompressed all four archives and checked every field against its
expected structure or value type. It checked the references between launch
records, resource IDs and the coefficient uploads. Both resolution headers
matched the output of the repository's CPU-only emitter byte for byte. Both
1080p headers also matched a trace-only reconstruction from the normalized
records. That reconstruction used recorded argument spans and slice
descriptors in place of reading the SDK, so local SDK parsing, slice hashes
and GPU execution were outside this check. The [reproduction guide](../tools/dlssg_stage_probe/profile/README.md)
gives the commands for checking both geometry tables without an SDK and
rebuilding both 1080p profiles with locally supplied SDK libraries.

| Material | Planned release scope |
| --- | --- |
| Vulkan executor, resource management, shared pair computation and phase scheduling | Keep the implementation and its build entry points in scope for a reproducible source release. Document where it uses the observed numerical ABI and local SDK slices. |
| SDK version identifiers, whole-library hashes and project measurements | Record provenance and distinguish measured values from hardware support claims. Keep observation counts and checks tied to their fixtures. |
| Execution contracts, dispatch and resource tables | Keep the normalized captures, generator and generated headers together in the planned release. Record unresolved scalar semantics and capture provenance alongside the code that consumes them. |
| Proprietary SDK binaries, extracted program binaries and actual coefficient bytes or weights | User-supplied local inputs only. |
| Synthetic figures and the annotated game experiment | Keep source and attribution visible. Their results apply to the stated test conditions. |

The [Full SDK terms](https://github.com/NVIDIA/DLSS/blob/v310.9.1/LICENSE.txt)
and [Lite SDK terms](https://github.com/NVIDIA/DLSS/blob/v310.9.16/LICENSE.txt)
contain restrictions on reverse engineering and technical limitations.
File format, hashes and the absence of executable bytes describe the
material's content. The release decision also needs the applicable terms
for how the material was obtained and what may be published. Apply the
same decision to the archives, their generated forms and the history that
would become visible with them. [Third-party notices](../THIRD_PARTY_NOTICES.md).
