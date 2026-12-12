# QEMU runtime — excluded from the GPL-3.0-only application

**Distribution status: blocked / not bundled.** This fork's application and project-authored code are licensed under GPL-3.0-only. The QEMU source selected by the upstream UTM build is a separate work with a GPL-2.0 default and file-level exceptions. A GPL-2.0-only file cannot be combined into the GPL-3.0-only application without additional permission from the relevant rightsholders.

Accordingly, this fork does not ship, link, embed, or publish the QEMU runtime as part of the GPL-3.0-only app. The QEMU-specific Swift interface and build/audit scripts may remain as clearly separated engineering references, but they do not grant permission to distribute a QEMU-enabled app. The core-only build is the only eligible app packaging path until a fully GPL-3.0-compatible runtime is selected and its complete source, object, dependency, firmware, notice and packaging closure is audited.

## Separate-source boundary

- QEMU/UTM source and binaries are not part of the GPL-3.0-only covered application.
- Keep each upstream file's original licence and notices. Do not change QEMU's licence by changing this repository's LICENSE.
- Do not copy GPL-2.0-only QEMU files into project-authored GPL-3.0-only source.
- A GPL-2.0-or-later file is not automatically GPL-3.0-compatible when combined with GPL-2.0-only files; inspect the exact linked closure.
- The presence of QEMU build scripts, audit reports, or an independently licensed source archive is not authorization to embed or redistribute a combined app.
- Any future runtime candidate must be separately licensed under GPL-3.0-or-later or a licence compatible with GPL-3.0, and must pass the file-level and dependency-closure review before it is enabled.

## Build and runtime status

The existing UTM/QEMU workflows are retained only as isolated engineering/audit machinery pending replacement or a compatible runtime decision. They must not be used to create a public QEMU-enabled IPA or release. Use the QEMU-free core-only workflow for eligible diagnostic app builds. A successful core-only build does not provide full-system VM functionality.

For QEMU's upstream terms and the specific files/dependencies, see [THIRD_PARTY_NOTICES.md](../../THIRD_PARTY_NOTICES.md) and [the distribution review checklist](../../docs/QEMU_DISTRIBUTION_REVIEW_CHECKLIST.md).
