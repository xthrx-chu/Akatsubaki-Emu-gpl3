# GPL-3.0-compatible upstream component shortlist

**Edition:** Akatsubaki Emu GPL-3 fork. **Application licence:** GPL-3.0-only.

This is a source-intake shortlist, not proof that any candidate is integrated, linked, enabled, or ready to ship. Each exact revision and its complete dependency closure must be audited before use. Preserve upstream licences; this repository's GPL-3.0-only licence does not relicense third-party material.

## Existing vendored snapshots

| Component | Upstream licence screening | Current status |
|---|---|---|
| Box64 | MIT | Vendored source-only at `third_party/upstream/box64`; not linked or enabled |
| Clean FEXCore | MIT baseline with separately licensed BSD/MIT support sources | Vendored filtered source-only at `third_party/upstream/fexcore-src`; Madeira GPL-3 changes are not in this clean snapshot |
| SDL3 | zlib, with separately licensed subcomponents | Vendored source-only at `third_party/upstream/SDL3`; optional HIDAPI licence choices and all notices require file-level verification |
| fmt | MIT | Vendored FEXCore dependency |
| xxHash | BSD-2-Clause | Vendored FEXCore dependency |
| unordered_dense | MIT | Vendored FEXCore dependency |

All existing snapshots remain source-only. Root-level licence screening does not establish file-level compatibility, iOS buildability, or runtime correctness.

## Candidates from Madeira and related projects

- [Madeira](https://github.com/willfaust/Madeira) is GPL-3.0-or-later with a Madeira Converter Exception. Its root licence is compatible in principle with this fork's GPL-3.0-only code, but Madeira's tree is mixed-provenance and includes separately licensed subprojects, submodules, build tools, firmware/data and Apple-specific components. Do not wholesale-copy or treat the root licence as covering every path.
- Madeira's FEX and DXMT forks preserve upstream MIT grants for upstream-origin code while applying GPL-3.0-or-later terms to Madeira's own later modifications. Track the exact fork commit and file provenance; do not relicense pre-existing MIT contributions.
- Madeira's Wine fork remains LGPL-2.1-or-later. Preserve LGPL source and relinking rights and audit every bundled library and build option.
- Madeira Dock is GPL-3.0-or-later with the Converter Exception; audit its dependencies and Apple-specific build inputs before import.
- Madeira's rpmalloc subtree preserves 0BSD for upstream-origin material and applies GPL-3.0-or-later only to identifiable Madeira-authored changes. Preserve the file-level split.
- Apple's Metal Shader Converter is governed by Apple's separate terms and Madeira's narrowly scoped converter exception. Exclude it unless the exact intended use and redistribution are independently permitted.
- Microsoft Visual C++ runtime redistributables are not to be copied; Madeira documents them as separately supplied, unmodified files under Microsoft's redistribution terms.

## Intake rules

1. Pin full commit IDs and archive hashes. Never vendor a moving branch.
2. Enumerate submodules, generated sources, build tools, firmware and transitive dependencies.
3. Record per-file SPDX identifiers and exceptions; preserve all upstream copyright and licence notices.
4. Exclude GPL-2.0-only, AGPL-only, proprietary, non-commercial, and otherwise incompatible material from the combined application.
5. LGPL components require the applicable source, modification, relinking and notice obligations to be met.
6. Keep independent projects and their separately licensed subtrees in distinct directories with explicit notices.
7. Do not import binaries or generated artifacts without source provenance and redistribution rights.
8. Run the project vendor validation and package inspection before enabling any component.

## Direct upstream links

- [Madeira source](https://github.com/willfaust/Madeira)
- [Madeira third-party notices](https://github.com/willfaust/Madeira/blob/main/THIRD-PARTY-NOTICES.md)
- [Madeira licence](https://github.com/willfaust/Madeira/blob/main/COPYING)
- [Madeira converter exception](https://github.com/willfaust/Madeira/blob/main/LICENSE-EXCEPTION.md)
- [Madeira FEX fork](https://github.com/willfaust/FEX)
- [Madeira DXMT fork](https://github.com/willfaust/DXMT)
- [Madeira Wine fork](https://github.com/willfaust/wine)
