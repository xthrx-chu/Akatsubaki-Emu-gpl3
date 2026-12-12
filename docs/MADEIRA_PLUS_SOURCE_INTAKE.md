# Madeira and Akatsubaki Plus source intake audit

**Target:** Akatsubaki Emu GPL-3 fork only  
**Application licence:** GPL-3.0-only  
**Status:** source-intake register; this file does not claim that the listed projects are vendored, built, linked, or shipped.

This fork must preserve the licence of every third-party file. The root GPL-3.0-only licence applies only to project-authored material and does not relicense upstream code. Import exact immutable snapshots through `third_party/upstream/manifest.json` only after the per-file inventory and complete dependency closure pass the vendor admission checks.

## Existing vendored snapshots

These are already present in the fork and remain source-only pending file-level and dependency review:

| Component | Upstream | Existing pin | Path | State |
|---|---|---|---|---|
| Box64 | [ptitSeb/box64](https://github.com/ptitSeb/box64) | `3c3aa710ae1513dfb5fe51ab00b572cf26c10834` | `third_party/upstream/box64` | MIT source snapshot; not linked |
| Clean FEXCore | [FEX-Emu/FEX](https://github.com/FEX-Emu/FEX) | `f9c0c5acf58cac6d553ead1c79224d4283e1d2c1` | `third_party/upstream/fexcore-src` | Clean MIT baseline plus separately noticed dependencies; not linked |
| SDL3 | [libsdl-org/SDL](https://github.com/libsdl-org/SDL) | `cac867d3352bfccf55b714d82ef501fc39309ab1` | `third_party/upstream/SDL3` | zlib source snapshot; not linked |
| fmt | [fmtlib/fmt](https://github.com/fmtlib/fmt) | `c07e2aa4b130b4fd359a1c6455a5201b17af01fa` | `third_party/upstream/fexcore-src/External/fmt` | MIT dependency |
| xxHash | [Cyan4973/xxHash](https://github.com/Cyan4973/xxHash) | `e626a72bc2321cd320e953a0ccf1584cad60f363` | `third_party/upstream/fexcore-src/External/xxhash` | BSD-2-Clause dependency |
| unordered_dense | [martinus/unordered_dense](https://github.com/martinus/unordered_dense) | `3234af2c03549bc85656bfd3a86993bf1cd8aef1` | `third_party/upstream/fexcore-src/External/unordered_dense` | MIT dependency |

## Madeira

Primary sources:

- [Madeira repository](https://github.com/willfaust/Madeira)
- [Madeira third-party notices](https://github.com/willfaust/Madeira/blob/main/THIRD-PARTY-NOTICES.md)
- [Madeira detailed licensing](https://github.com/willfaust/Madeira/blob/main/docs/LICENSING.md)
- [Madeira build instructions](https://github.com/willfaust/Madeira/blob/main/docs/BUILDING.md)
- [Madeira licence](https://github.com/willfaust/Madeira/blob/main/LICENSE)
- [Madeira Converter Exception](https://github.com/willfaust/Madeira/blob/main/LICENSE-EXCEPTION.md)

Madeira's own project code is GPL-3.0-or-later with an additional, narrow Converter Exception. That does not cover its whole tree. The repository contains independent forks, submodules, generated files, build tools, firmware/data, and components with their own licences.

| Madeira component | Licence/provenance recorded by Madeira | Intake decision |
|---|---|---|
| [FEX fork](https://github.com/willfaust/FEX) | Upstream-origin code remains MIT; identifiable Madeira modifications are GPL-3.0-or-later with the exception | Candidate. Pin fork commit and preserve per-file upstream/Madeira authorship split. Do not merge it into the clean MIT FEXCore snapshot. |
| [Wine fork](https://github.com/willfaust/wine) | LGPL-2.1-or-later | Candidate. Preserve LGPL source, modification notices, and relinking rights; audit every bundled library and build option. |
| [DXMT fork](https://github.com/willfaust/dxmt) | Upstream-origin MIT plus Madeira GPL-3.0-or-later modifications; imported D3D9/DXSO material has a separate LGPL-2.1-or-later boundary | Candidate only after file-by-file provenance and dependency review. Preserve LGPL terms for the D3D9/DXSO subtree. |
| [Madeira Dock](https://github.com/willfaust/madeira-dock) | GPL-3.0-or-later with the Converter Exception | Candidate. Audit its independent dependency/build closure and Apple-specific inputs. |
| [rpmalloc fork](https://github.com/willfaust/rpmalloc) | 0BSD upstream material; identifiable Madeira modifications GPL-3.0-or-later with exception | Candidate. Keep upstream and Madeira-authored files separately attributed. |
| FFmpeg, GnuTLS, Nettle, GMP and LLVM inputs | Individually licensed; Madeira records versions, build configuration and usage in its notices | Do not bulk-copy. Select only exact components and configurations after their source, linking, notices and platform requirements are inventoried. |
| Apple Metal Shader Converter | Apple's separate terms; Madeira's exception is narrow | Exclude unless the exact intended use and redistribution are independently confirmed as permitted. |
| Microsoft Visual C++ runtime DLLs | Microsoft redistribution terms; Madeira says these are not redistributed | Exclude. Do not vendor. |

The root Madeira licence is compatible in principle with GPL-3.0-only code, but a root-level licence check is not enough to import a whole checkout. The Madeira FEX, Wine, DXMT, rpmalloc and Dock forks are separate source projects and must each have their own source pin and inventory.

## Akatsubaki Plus roadmap candidates

The Plus integration plan names the following candidates. The plan is a feature roadmap, not proof that all projects are currently used, imported, or licensed for this fork.

| Candidate | Direct source | GPL-3 fork intake status |
|---|---|---|
| Madeira FEXCore | [willfaust/FEX](https://github.com/willfaust/FEX) | Same split as above; import only with pinned per-file provenance |
| Madeira Wine ARM64EC | [willfaust/wine](https://github.com/willfaust/wine) | LGPL-2.1-or-later candidate; relinking/source obligations apply |
| madeira-d3d12 | [Madeira repository](https://github.com/willfaust/Madeira) | Identify exact source subtree/revision and its licence before intake |
| MoltenVK | [KhronosGroup/MoltenVK](https://github.com/KhronosGroup/MoltenVK) | Apache-2.0 is GPLv3-compatible in principle; exact transitive closure still required |
| SPIRV-Cross | [KhronosGroup/SPIRV-Cross](https://github.com/KhronosGroup/SPIRV-Cross) | Apache-2.0 is GPLv3-compatible in principle; pin and audit exact revision/dependencies |
| ANGLE | [google/angle](https://github.com/google/angle) | Curate BSD-3-Clause project files only; do not wholesale-import Chromium/LLVM/Mesa/Dawn dependency trees |
| DroidDeck | [Droid-Deck/DroidDeck](https://github.com/Droid-Deck/DroidDeck) | Project-authored GPL-3.0-only candidate; audit bundled components and Android-only assumptions |
| iDeck | [kuscholar/iDeck](https://github.com/kuscholar/iDeck) | Audit exact fork provenance, Madeira exception scope and imported upstream files individually |
| AntiMicroX | [AntiMicroX/antimicrox](https://github.com/AntiMicroX/antimicrox) | Candidate only after checking current licence, bundled libraries and desktop dependencies |
| OpenXR SDK | [KhronosGroup/OpenXR-SDK](https://github.com/KhronosGroup/OpenXR-SDK) | Apache-2.0 candidate; SDK is not itself an OpenXR runtime |
| WiVRn | [WiVRn/WiVRn](https://github.com/WiVRn/WiVRn) | Audit current licence, codecs, transport and platform dependencies before intake |
| OpenVINS | [rpng/open_vins](https://github.com/rpng/open_vins) | Audit current licence, third-party math/vision libraries and sensor dependencies |
| Sunshine | [LizardByte/Sunshine](https://github.com/LizardByte/Sunshine) | Audit current licence and full server/codec dependency closure; likely separate service rather than an iOS app dependency |
| Android Debug Bridge | [platform/tools/base](https://android.googlesource.com/platform/packages/modules/adb) | Audit Android Open Source Project notices and exact selected modules; do not import an entire Android platform tree |
| ARM64e/PAC diagnostics | No external source specified | Implement only through Apple-supported signed host APIs; no downloaded executable payloads or ABI rewriting |

## Hard exclusions and admission rules

- QEMU's GPL-2.0-only file paths are not part of this GPL-3.0-only application. Do not link or package QEMU/UTM runtime frameworks, QEMU firmware/data, or a QEMU-enabled IPA. A separately licensed upstream project may remain documented or in an isolated source area only when its boundary is real and it is not combined with the app.
- Do not import AGPL-only, proprietary, non-commercial, unknown, or unreviewed code into this GPL-3-only vendor set.
- Do not copy game binaries, Steam proprietary components, Apple proprietary tools, Microsoft runtime DLLs, signing assets, or firmware/data without explicit redistribution rights and exact provenance.
- Apache-2.0, LGPL, AGPL, GPL-3.0-or-later, permissive licences and exceptions require their own obligations and exact combined-work review; never collapse them into a blanket project-wide GPL notice.
- Every new import requires a 40-character immutable commit, source archive SHA-256, exact source filter, submodule/dependency pins, a complete file inventory, SPDX/provenance for each included file, exclusions, notices, and build/link/package tests. Unknown files fail closed.
- Keep source snapshots disabled until an Apple-target build, adapter, regression tests, package inspection and device acceptance exist.

This register is not a legal opinion and does not certify the current vendored snapshots. It records the boundary needed to make later imports reproducible and reviewable.
