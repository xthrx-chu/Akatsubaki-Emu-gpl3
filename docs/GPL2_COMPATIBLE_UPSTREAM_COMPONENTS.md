# GPL-3.0-compatible upstream component shortlist

**Edition:** Akatsubaki Emu GPL-3 fork. **Application licence:** GPL-3.0-only.

This is a source-intake shortlist, not proof that any candidate is integrated, linked, enabled, or ready to ship. Each exact revision and its complete dependency closure must be audited before use. Preserve upstream licences; this repository's GPL-3.0-only licence does not relicense third-party material.

## Existing vendored snapshots

| Component | Upstream licence screening | Current status |
|---|---|---|
| [Box64](https://github.com/ptitSeb/box64) | MIT | Vendored source-only at `third_party/upstream/box64`; not linked or enabled |
| [Clean FEXCore](https://github.com/FEX-Emu/FEX) | MIT baseline with separately licensed BSD/MIT support sources | Vendored filtered source-only at `third_party/upstream/fexcore-src`; Madeira GPL-3 changes are not in this clean snapshot |
| [SDL3](https://github.com/libsdl-org/SDL) | zlib, with separately licensed subcomponents | Vendored source-only at `third_party/upstream/SDL3`; optional HIDAPI licence choices and all notices require file-level verification |
| [fmt](https://github.com/fmtlib/fmt) | MIT | Vendored FEXCore dependency |
| [xxHash](https://github.com/Cyan4973/xxHash) | BSD-2-Clause | Vendored FEXCore dependency |
| [unordered_dense](https://github.com/martinus/unordered_dense) | MIT | Vendored FEXCore dependency |

All existing snapshots remain source-only. Root-level licence screening does not establish file-level compatibility, iOS buildability, or runtime correctness.

## Candidates from Madeira and related projects

- [Madeira](https://github.com/willfaust/Madeira) is GPL-3.0-or-later with a Madeira Converter Exception. Its root licence is compatible in principle with this fork's GPL-3.0-only code, but Madeira's tree is mixed-provenance and includes separately licensed subprojects, submodules, build tools, firmware/data and Apple-specific components. Do not wholesale-copy or treat the root licence as covering every path.
- Madeira's [FEX fork](https://github.com/willfaust/FEX) and [DXMT fork](https://github.com/willfaust/dxmt) preserve upstream MIT grants for upstream-origin code while applying GPL-3.0-or-later terms to Madeira's own later modifications. Track exact fork commits and file provenance; do not relicense pre-existing MIT contributions.
- Madeira's [Wine fork](https://github.com/willfaust/wine) remains LGPL-2.1-or-later. Preserve LGPL source and relinking rights and audit every bundled library and build option.
- [Madeira Dock](https://github.com/willfaust/madeira-dock) is GPL-3.0-or-later with the Converter Exception; audit its dependencies and Apple-specific build inputs before import.
- Madeira's [rpmalloc fork](https://github.com/willfaust/rpmalloc) preserves 0BSD for upstream-origin material and applies GPL-3.0-or-later only to identifiable Madeira-authored changes. Preserve the file-level split.
- Apple's Metal Shader Converter is governed by Apple's separate terms and Madeira's narrowly scoped converter exception. Exclude it unless the exact intended use and redistribution are independently permitted.
- Microsoft Visual C++ runtime redistributables are not to be copied; Madeira documents them as separately supplied, unmodified files under Microsoft's redistribution terms.

## Compatibility rules

1. GPL-2.0-only material is incompatible with this GPL-3.0-only combined application unless every relevant rightsholder grants additional permission or relicenses the affected material. GPL-2.0-or-later material may be used under GPL-3.0 where its actual notices permit that choice.
2. Apache-2.0 is compatible with GPL-3.0 under GPLv3 section 7; retain Apache notices and all applicable conditions. This does not make Apache-2.0 compatible with GPL-2.0-only.
3. AGPL-3.0 may be combined with GPLv3 under AGPLv3 section 13, subject to the resulting work's AGPL obligations. Do not assume this is a GPL-3.0-only distribution without reviewing the complete combination.
4. MIT, BSD, ISC, zlib, 0BSD and similar permissive licences are generally compatible, subject to preserving their notices and reviewing patent/advertising clauses and file-level exceptions.
5. LGPL-2.1-or-later and LGPL-3.0-or-later components can be combined with GPLv3 when their respective terms are met. Preserve complete corresponding source, notices, modifications and relinking rights as applicable.
6. Pin full commit IDs and archive hashes. Never vendor a moving branch.
7. Enumerate submodules, generated sources, build tools, firmware and transitive dependencies.
8. Record per-file SPDX identifiers and exceptions; preserve all upstream copyright and licence notices.
9. Keep independent projects and their separately licensed subtrees in distinct directories with explicit notices.
10. Do not import binaries or generated artifacts without source provenance and redistribution rights.
11. Run the project vendor validation and package inspection before enabling any component.

Unknown, missing, ambiguous, or GPL-2.0-only evidence fails closed. This shortlist is an engineering inventory, not a legal opinion.

## Direct upstream links

- [Madeira source](https://github.com/willfaust/Madeira)
- [Madeira third-party notices](https://github.com/willfaust/Madeira/blob/main/THIRD-PARTY-NOTICES.md)
- [Madeira GPL-3.0-or-later licence](https://github.com/willfaust/Madeira/blob/main/LICENSE)
- [Madeira converter exception](https://github.com/willfaust/Madeira/blob/main/LICENSE-EXCEPTION.md)
- [Madeira FEX fork](https://github.com/willfaust/FEX)
- [Madeira DXMT fork](https://github.com/willfaust/dxmt)
- [Madeira Wine fork](https://github.com/willfaust/wine)
- [Madeira Dock](https://github.com/willfaust/madeira-dock)
- [Madeira rpmalloc fork](https://github.com/willfaust/rpmalloc)
