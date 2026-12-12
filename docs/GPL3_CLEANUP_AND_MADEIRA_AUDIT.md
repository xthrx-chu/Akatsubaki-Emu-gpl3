# GPL-3.0 fork cleanup and Madeira integration audit

**Scope:** this document applies only to [xthrx-chu/Akatsubaki-Emu-gpl3](https://github.com/xthrx-chu/Akatsubaki-Emu-gpl3). Do not apply these changes to [Akatsubaki-Emu/Akatsubaki-Emu](https://github.com/Akatsubaki-Emu/Akatsubaki-Emu).

**Application licence:** GPL-3.0-only. Third-party works keep their own licences unless every relevant copyright holder has expressly granted a compatible alternative. A project-level GPL-3 declaration does not relicense embedded dependencies, submodules, patches, firmware, generated files or binary inputs.

## Immediate distribution policy

1. No GPL-2.0-only source or object may be linked into, embedded in, or distributed as part of the GPL-3.0-only application unless every relevant rightsholder grants explicit additional permission/relicensing.
2. QEMU is not admitted to this application's distribution set. QEMU's project-level licence is GPL version 2 and its tree contains file-level exceptions and GPL-2.0-only code. The existing QEMU/UTM build and runtime packaging path must remain disabled for GPL-3 releases until a file/object/dependency closure is proven GPL-3-compatible or separately relicensed. TCI is not a licence workaround.
3. Do not delete unrelated project functionality. Keep independent source, tests, documentation and clean-room interfaces where they do not cause an incompatible combined work. Keep excluded components outside app targets and release artifacts.
4. LGPL components may be retained under their own licence only after the applicable source, notices, relinking/replacement and object-file obligations are satisfied. LGPL-2.1-or-later is not automatically GPL-3-compatible for every combination; review the exact version and combination.
5. Apache-2.0 is generally compatible with GPL-3.0, but preserve its NOTICE, patent and attribution requirements. MIT, BSD, ISC, zlib and 0BSD components retain their own notices.
6. AGPL, GPL-2.0-only, proprietary assets, Apple agreement-bound binaries, Microsoft redistributables, firmware and model/data assets require separate explicit clearance. Do not assume that a GPL-3 project licence covers them.
7. Never claim a vendored source is integrated or distributable merely because its repository is present. Record immutable commit, archive hash, file-level SPDX, nested repositories, generated inputs, patch provenance, build flags, linked objects, runtime payload and corresponding-source location.

## Madeira upstream — pinned submodules

Upstream: [willfaust/Madeira](https://github.com/willfaust/Madeira)  
Build and licence references: [README](https://github.com/willfaust/Madeira/blob/main/README.md), [BUILDING.md](https://github.com/willfaust/Madeira/blob/main/BUILDING.md), [LICENSING.md](https://github.com/willfaust/Madeira/blob/main/docs/LICENSING.md), [THIRD-PARTY-NOTICES.md](https://github.com/willfaust/Madeira/blob/main/THIRD-PARTY-NOTICES.md), [LICENSE-EXCEPTION.md](https://github.com/willfaust/Madeira/blob/main/LICENSE-EXCEPTION.md).

The upstream Madeira repository declares GPL-3.0-or-later plus a Madeira Converter Exception. That exception is not a blanket relicensing grant: the text limits it to Madeira-authored material and named Madeira-authored modifications. Do not apply it to upstream Wine, unrelated contributors' work, or third-party libraries.

The following submodule commits are pinned by Madeira's current main tree. They are audit inputs, not permission to merge all of their contents into this app:

| Component | Exact upstream snapshot | Licence boundary / disposition |
|---|---|---|
| FEX fork | [willfaust/FEX @ 1dc6ed4932bd231df1c53dd7b8043ffdee0ac34a](https://github.com/willfaust/FEX/tree/1dc6ed4932bd231df1c53dd7b8043ffdee0ac34a) | FEX upstream MIT portions remain MIT; Madeira-authored changes are GPL-3.0-or-later with the converter exception where covered. rpmalloc retains 0BSD upstream terms and separate author attribution. Audit nested submodules and each modified file. |
| Wine fork | [willfaust/wine @ ddf92babc5ba71f4586cc4713f5a8eb39f63d39b](https://github.com/willfaust/wine/tree/ddf92babc5ba71f4586cc4713f5a8eb39f63d39b) | Madeira's licensing record distinguishes its LGPL-2.1-or-later branch from a retired GPL-converted branch. Use only the exact LGPL branch and verify every patch, file and dependency; do not relicense Wine under the converter exception. |
| DXMT fork | [willfaust/dxmt @ 3d62913b75fb8b21ad6494f9d9f9853b19d9a014](https://github.com/willfaust/dxmt/tree/3d62913b75fb8b21ad6494f9d9f9853b19d9a014) | Upstream MIT material remains MIT; Madeira-authored changes may be GPL-3.0-or-later with the exception. The imported D3D9/DXSO frontend is separately documented as LGPL-2.1-or-later; preserve that choice and its obligations. |
| Madeira Dock | [willfaust/madeira-dock @ 67780ba92e60dbfac4fe80eaf2ce34b9ea1a1c60](https://github.com/willfaust/madeira-dock/tree/67780ba92e60dbfac4fe80eaf2ce34b9ea1a1c60) | GPL-3.0-or-later with Madeira Converter Exception. Separate program; its LLVM/MinGW runtime and all dependencies require their own notices and source review. |

Other Madeira sources and build inputs must also be individually audited. The upstream notices identify GnuTLS, Nettle, GMP, FFmpeg, fmt, xxHash, Cephes, SoftFloat, Mesa, MoltenVK, SPIRV-Cross, SPIRV-Tools, cereal, vkd3d-proton, LuaJIT, Microsoft DXIL and Apple Metal Shader Converter among the components or optional outputs. They are not all automatically suitable for this app. In particular, Apache-2.0 dependencies are acceptable in principle under GPL-3 but not under a GPL-2-only host; LGPL static-link obligations remain; proprietary Apple/Microsoft files are not covered by GPL; and GPL-3.0-only changes must not be folded into a different edition without checking that edition's licence.

## Vendor admission requirements

A Madeira component may be imported only after all of the following are committed in this fork:

- exact commit SHA and archive hash for the parent and every nested submodule;
- a per-file SPDX inventory covering every imported source, header, generated file and bundled resource;
- separate licence and provenance records for each patch and fork-authored change;
- full transitive dependency and toolchain inventory, including build-time tools where their output is copied into the app;
- exclusions for GPL-2.0-only, AGPL, proprietary, unlicensed and unknown material;
- retained original licence texts, copyright notices, NOTICE files and modification notices;
- exact build configuration and linked-object/framework inventory;
- complete corresponding source, scripts and reproducible build instructions;
- LGPL relinking/replacement compliance where applicable;
- package-level verification proving excluded files and binaries are absent.

The existing vendor gate intentionally rejects a new import without a commit-bound JSON file inventory. Do not weaken that gate to admit a large unreviewed tree. Keep the clean upstream FEXCore snapshot separate from Madeira's GPL-3-modified FEX fork.

## Existing vendor lock correction

The application licence is GPL-3.0-only. `third_party/upstream/manifest.json` already records that value; `third_party/upstream/LOCK.json` must match it. Legacy vendored Box64, SDL3 and clean FEXCore snapshots remain source-only and pending per-file/dependency review until their inventories are complete.

## Direct source links

- [Madeira main repository](https://github.com/willfaust/Madeira)
- [Madeira source tree](https://github.com/willfaust/Madeira/tree/main)
- [Madeira licensing analysis](https://github.com/willfaust/Madeira/blob/main/docs/LICENSING.md)
- [Madeira third-party notices](https://github.com/willfaust/Madeira/blob/main/THIRD-PARTY-NOTICES.md)
- [Madeira converter exception](https://github.com/willfaust/Madeira/blob/main/LICENSE-EXCEPTION.md)
- [Madeira build instructions](https://github.com/willfaust/Madeira/blob/main/BUILDING.md)
- [Madeira FEX fork](https://github.com/willfaust/FEX)
- [Madeira Wine fork](https://github.com/willfaust/wine)
- [Madeira DXMT fork](https://github.com/willfaust/dxmt)
- [Madeira Dock](https://github.com/willfaust/madeira-dock)

This is an engineering inventory and release gate, not a legal opinion or a claim that the Madeira codebase has been fully imported.
