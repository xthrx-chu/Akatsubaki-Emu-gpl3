# QEMU runtime exclusion and future compatibility review

**Current decision: QEMU is not part of the GPL-3.0-only application and must not be embedded, linked, or published in an app package.** This document is an engineering gate, not legal advice or approval to distribute a QEMU-enabled build.

## Project licence

Project-authored application source, build/test code, CI workflows, configuration and documentation are licensed under GNU GPL-3.0-only, except for files with separate third-party or reserved-brand terms recorded in the repository. The project licence does not relicense third-party code.

The QEMU project has a GPL-2 default and file-level licensing exceptions. GPL-2.0-only material is not compatible with a GPL-3.0-only combined work. The UTM project has Apache-2.0-licensed material and also builds and packages QEMU plus dependencies; neither the UTM root licence nor QEMU's root licence classifies the final linked runtime.

## Mandatory exclusion

- Do not link QEMU, UTM-derived runtime code, QEMU frameworks, or QEMU firmware/data into the GPL-3.0-only app.
- Do not publish a QEMU-enabled IPA or release from this fork.
- Keep QEMU-related source/build material clearly separated and preserve its original licences and notices.
- Use the QEMU-free core-only app workflow for diagnostic app packages.
- Do not interpret a successful QEMU compile, source audit, or standalone archive as permission to combine it with the app.

## Requirements before reconsidering a runtime

A future candidate must be independently shown to be GPL-3.0-compatible. The review must cover the exact pinned source revision, every linked source file and object, generated code, patches, build scripts, submodules, static and dynamic dependencies, firmware, data, notices, and the final app package. Unknown, missing, GPL-2.0-only, or otherwise incompatible terms are blockers. Preserve corresponding source and build instructions for every distributed component, including any LGPL relinking requirements.

A separately licensed component may remain in the repository only when its files and distribution boundary are explicit, its original notices are retained, and it is not combined with the GPL-3.0-only application contrary to its licence.

## Required evidence

1. Exact immutable source commits and archive hashes.
2. File-level SPDX inventory with source-to-object mapping for every runtime variant.
3. Complete transitive dependency and firmware/data inventory.
4. All licence texts, copyright and modification notices, patent notices, and source/build scripts.
5. A final-package inspection proving that excluded components are absent.
6. A documented compatibility decision for the exact combined work, not merely the upstream project names.

Until every item is complete and compatible, the distribution gate stays closed.
