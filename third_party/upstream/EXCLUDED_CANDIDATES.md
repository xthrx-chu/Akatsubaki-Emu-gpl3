# Excluded and Not-Yet-Admitted Upstream Candidates

**Edition:** Akatsubaki Emu GPL-3 fork  
**Host licence:** GPL-3.0-only  
**Policy:** This register is separate from the immutable vendor lock. It records projects or components that must not enter the GPL-3.0-only application until the exact source files, dependencies, and distribution boundary have been reviewed. A project's root licence is not sufficient evidence that every file or dependency is compatible.

## Explicit exclusions

| Project / component | Upstream | Exclusion boundary | Reason |
|---|---|---|---|
| QEMU runtime and UTM-derived runtime bundle | https://github.com/utmapp/qemu ; https://github.com/utmapp/UTM | QEMU-linked files, UTM build/patch inputs, embedded frameworks, firmware and data | The selected QEMU 10.0.12-utm tree has GPL-2.0-only file paths and a mixed file-level licence closure. UTM-authored material is Apache-2.0. The current app/runtime combination has not passed a GPL-3.0 compatibility review. Keep the runtime outside the app and do not publish a QEMU-enabled IPA. |
| a32rt | https://github.com/zw3rk/a32rt | Entire project | Explicitly excluded by project scope; do not fetch or vendor. |
| MoltenVK | https://github.com/KhronosGroup/MoltenVK | Entire project for this edition | Not admitted; do not add it as a DXVK/VKD3D Vulkan-on-Metal dependency without a new exact-revision review. |
| SPIRV-Cross | https://github.com/KhronosGroup/SPIRV-Cross | Entire project for this edition | Not admitted; separate from SPIRV-Headers. |
| OpenXR SDK | https://github.com/KhronosGroup/OpenXR-SDK | Entire project for this edition | Not admitted. |
| Sunshine | https://github.com/LizardByte/Sunshine | Entire project for this edition | Not in the current product scope; do not infer permission to copy or integrate it. |
| DroidDeck / iDeck | https://github.com/Droid-Deck/DroidDeck ; https://github.com/kuscholar/iDeck | No upstream source copied by this register | Reference-only unless a later file-level review and provenance record admits specific files. |
| Proton incompatible components | https://github.com/ValveSoftware/Proton | Any component, patch, submodule, generated source or dependency with incompatible or unresolved terms | Proton is mixed-licence; no blanket repository import or licence approval. |

GPL-2.0-only material is not compatible with a GPL-3.0-only combined work absent additional permission from every relevant rightsholder. Plain Apache-2.0 and GPL-3.0-compatible terms are not blanket exclusions: GPLv3 permits additional terms under section 7, but each file and dependency still needs review. AGPL-3.0 material may be combined with GPLv3 under the terms of AGPLv3 section 13; preserve its obligations and notices. Unknown, missing, ambiguous, or otherwise incompatible licence evidence fails closed. Never silently relicense, strip notices, or use dynamic loading as a workaround for incompatible terms.

## Requested projects not yet admitted

These projects are requested for GPL-3-compatible source intake. They are **not imported by this register**. Pin exact revisions and audit complete source/dependency closures before importing or enabling them.

| Project | Candidate licence family / review direction | Admission gate |
|---|---|---|
| [QEMU](https://github.com/qemu/qemu) | GPL-2.0-or-later default with GPL-2.0-only and separately licensed files | Do not treat the project-level licence as sufficient. Any future runtime must exclude every GPL-2.0-only file unless separately relicensed, and audit exact source/object closure, generated inputs, patches, submodules, dependencies, firmware and data. |
| [Madeira](https://github.com/willfaust/Madeira) | GPL-3.0-or-later with Madeira Converter Exception; mixed-provenance submodules and dependencies | Import only specifically audited GPL-3-compatible portions. Preserve original MIT, 0BSD, LGPL, BSD and other per-file terms. Do not copy Apple's Metal Shader Converter or Microsoft runtime files. Do not assume Madeira's root licence covers its submodules or dependencies. |
| [FEX-Emu](https://github.com/FEX-Emu/FEX) | MIT upstream baseline; Madeira fork modifications from 2026-08-28 are GPL-3.0-or-later with exception | Keep clean upstream MIT FEXCore distinct from Madeira-modified GPL-3.0-or-later contributions. Pin commits and record authorship/file provenance. |
| [Wine](https://github.com/wine-mirror/wine) / Madeira Wine fork | LGPL-2.1-or-later | Potentially compatible with GPLv3, subject to exact file/dependency audit, notices, corresponding source and LGPL relinking requirements. |
| [DXMT](https://github.com/willfaust/dxmt) | Mixed upstream MIT and Madeira GPL-3.0-or-later changes; some imported D3D9 material is LGPL-2.1-or-later | Use the canonical repository URL and exact fork commit only after per-file provenance review; preserve LGPL obligations. |
| [Madeira Dock](https://github.com/willfaust/Madeira) | GPL-3.0-or-later with Converter Exception | Audit its own source and LLVM/MinGW/runtime notices and all build inputs before import. |
| [rpmalloc](https://github.com/willfaust/rpmalloc) | 0BSD upstream portions; identifiable Madeira-authored changes GPL-3.0-or-later | Preserve the per-file split and commit provenance. |
| [DXVK](https://github.com/doitsujin/dxvk) | zlib/libpng project licence candidate | Pin and audit DirectX headers, Vulkan-Headers, SPIRV-Headers, libdisplay-info, dxbc-spirv and selected runtime dependencies. Vulkan backend dependencies require separate review. |
| [VKD3D-Proton](https://github.com/HansKristian-Work/vkd3d-proton) | LGPL-2.1-or-later candidate | Audit exact dependencies and satisfy LGPL source/relinking obligations. |
| [Capstone](https://github.com/capstone-engine/capstone) | BSD-family candidate | Exclude separately licensed bindings such as Apache-2.0 VB6 material unless specifically approved; audit selected source/header/generated files. |
| [Zydis](https://github.com/zyantific/zydis) and [Zycore](https://github.com/zyantific/zycore-c) | MIT candidates | Pin matching revisions and audit generated decoder/encoder tables and all notices. |
| [virglrenderer](https://gitlab.freedesktop.org/virgl/virglrenderer) | MIT candidate | Audit Mesa-derived files and EGL/GLES/GL/Vulkan, libepoxy, libdrm and other linked dependencies. |
| [libslirp](https://gitlab.freedesktop.org/libslirp/libslirp) | BSD-3-Clause candidate | Verify exact revision, notices, submodules and host socket/event-loop dependencies. |
| [zstd](https://github.com/facebook/zstd) | BSD OR GPL-2.0; select BSD | Select BSD explicitly and audit every included file and generated source. |
| [ANGLE](https://github.com/google/angle) | BSD-3-Clause project core candidate | Admit only an individually inventoried compatible closure; exclude any unresolved or incompatible third-party component. |

## Already vendored, but not cleared for integration

The following pinned snapshots already exist under `third_party/upstream/`: Box64, clean upstream FEXCore, SDL3, fmt, xxHash and unordered_dense. Their immutable commits, archive hashes, file counts and sizes are recorded in `LOCK.json` and `manifest.json`.

Their status is **vendored-source-only**, not proof that every file or transitive dependency has passed the required per-file audit:

- FEXCore remains the clean MIT upstream baseline; exclude Madeira's GPL-3.0-or-later fork modifications from that snapshot. Preserve BSD/Cephes/SoftFloat and other embedded notices.
- SDL3's optional HIDAPI licence choices require file-level selection and verification. Do not select GPL-3.0-only HIDAPI material unless the relevant GPLv3 obligations are deliberately accepted.
- Box64 and all other imported trees require per-file and dependency-closure review before build/link enablement.
- fmt, xxHash and unordered_dense retain their independent upstream pins and notices.

## Mandatory admission record

Before any new source is imported, add a manifest entry containing the canonical upstream URL, immutable 40-character commit, exact root licence file, target path, source filter, pinned submodule/dependency revisions and an audit record identifying:

1. Every included source, header, script, patch, generated file and data file, with its applicable SPDX identifier or documented licence evidence.
2. Every bundled dependency, submodule, vendored copy, build tool and generated-code input that contributes to the selected build/link closure.
3. Exact exclusions and why they are outside the imported source filter or disabled build profile.
4. Required copyright, licence, attribution, NOTICE, corresponding-source and LGPL relinking materials.
5. Archive SHA-256, file count and byte count, independently checked after safe extraction.
6. The build/link target and tests proving excluded components cannot be compiled, linked, enabled or packaged.

Keep all admitted snapshots disabled and source-only until the audit and integration gates pass. CPU translation, OS compatibility, graphics translation, input, and full-system emulation remain separate architectural subsystems.
