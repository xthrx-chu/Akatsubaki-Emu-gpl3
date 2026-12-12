# GPL-3.0 vendor and compatibility register

**Repository:** Akatsubaki Emu GPL-3 fork only  
**Application licence:** GPL-3.0-only  
**Policy:** retain each upstream component under its actual licence; do not relabel third-party code as GPL-3.0. Admit source only from an immutable commit after file-level and transitive-dependency review. A compatible licence does not establish iOS/tvOS buildability or runtime integration.

## Edition boundary

This register applies only to [xthrx-chu/Akatsubaki-Emu-gpl3](https://github.com/xthrx-chu/Akatsubaki-Emu-gpl3). Do not modify or synchronize changes into [Akatsubaki-Emu/Akatsubaki-Emu](https://github.com/Akatsubaki-Emu/Akatsubaki-Emu).

The GPL-3.0-only application can in principle combine with GPL-3.0-only, GPL-3.0-or-later, Apache-2.0, MIT, BSD, ISC, zlib and LGPL-2.1-or-later components, subject to each licence's conditions and the exact source/object closure. GPL-2.0-only, AGPL-family and proprietary components are not admitted into the combined application by this policy. GPL-2.0-or-later files may be GPL-3-compatible, but must be distinguished from GPL-2.0-only files at file level. LGPL components require the applicable notices, corresponding source and relinking/replacement rights. A top-level project licence never overrides a nested component's licence.

## Existing source snapshots

The following are already vendored in `third_party/upstream`; their presence is source-only, not proof of complete clearance or working runtime support.

| Component | Direct source | Pinned revision | Licence basis | Current status |
|---|---|---|---|---|
| Box64 | https://github.com/ptitSeb/box64 | `3c3aa710ae1513dfb5fe51ab00b572cf26c10834` | MIT | Vendored; per-file/dependency audit and iOS host port pending |
| Clean FEXCore | https://github.com/FEX-Emu/FEX | `f9c0c5acf58cac6d553ead1c79224d4283e1d2c1` | MIT upstream plus retained BSD SoftFloat/Cephes notices | Vendored; source-only; keep separate from Madeira-modified fork |
| SDL3 | https://github.com/libsdl-org/SDL | `cac867d3352bfccf55b714d82ef501fc39309ab1` | zlib; HIDAPI selection must use its BSD/original option | Vendored; source-only |
| fmt | https://github.com/fmtlib/fmt | `c07e2aa4b130b4fd359a1c6455a5201b17af01fa` | MIT | Vendored FEX dependency |
| xxHash | https://github.com/Cyan4973/xxHash | `e626a72bc2321cd320e953a0ccf1584cad60f363` | BSD-2-Clause | Vendored FEX dependency |
| unordered_dense | https://github.com/martinus/unordered_dense | `3234af2c03549bc85656bfd3a86993bf1cd8aef1` | MIT | Vendored FEX dependency |

The authoritative pins and per-source audit states remain in [third_party/upstream/manifest.json](../third_party/upstream/manifest.json) and [LOCK.json](../third_party/upstream/LOCK.json). Do not mark pending entries cleared merely because their root licence is compatible.

## Akatsubaki Plus inventory

Source project: https://github.com/Akatsubaki-Emu/akatsubaki-plus  
Its own code is GPL-3.0-or-later. Its README identifies these as proposed evaluations, not completed or bundled integrations. The Plus repository currently contains only its project licence and README; its feature roadmap is not a licence grant to copy third-party projects wholesale.

| Project/resource named by Plus | Direct source | Stated licence family / disposition for this fork |
|---|---|---|
| DroidDeck | https://github.com/Droid-Deck/DroidDeck | GPL-3.0-only project code; compatible in principle; import only required files with notices and dependency closure |
| iDeck | https://github.com/kuscholar/iDeck | GPL-3.0-or-later project code per Plus inventory; verify exact revision/files before import |
| AntiMicroX | https://github.com/AntiMicroX/antimicrox | GPL-3.0-family; compatible in principle; desktop dependencies/platform port need review |
| OpenXR SDK | https://github.com/KhronosGroup/OpenXR-SDK | Apache-2.0; GPL-3 compatible in principle; audit exact dependencies and Apple support |
| WiVRn | https://github.com/WiVRn/WiVRn | GPL-3.0-family; compatible in principle; Linux/Android runtime assumptions need port |
| OpenVINS | https://github.com/rpng/open_vins | GPL-3.0-family; compatible in principle; audit bundled dependencies |
| OpenCV | https://github.com/opencv/opencv | Apache-2.0; compatible in principle; audit selected modules/build dependencies |
| MediaPipe | https://github.com/google-ai-edge/mediapipe | Apache-2.0 project code; audit bundled third-party dependencies and selected files |
| Sunshine | https://github.com/LizardByte/Sunshine | GPL-3.0-or-later; compatible in principle; platform, codec and dependency closure review required |
| ADB | https://android.googlesource.com/platform/packages/modules/adb | Apache-2.0 / Android project notices; select files and dependencies individually |
| WinNative | https://github.com (canonical URL/revision must be confirmed) | GPL-3.0-or-later per Plus roadmap; do not import until canonical source and exact licence verified |
| Bannerlator | https://github.com (canonical URL/revision must be confirmed) | GPL-3.0-or-later per Plus roadmap; do not import until canonical source and exact licence verified |
| DroidDeck-Components | https://github.com (canonical URL/revision must be confirmed) | GPL-3.0-or-later per Plus roadmap; do not import until canonical source and exact licence verified |
| a32rt | https://github.com/zw3rk/a32rt | Apache-2.0; compatible in principle; Linux ARM32 assumptions require port |
| D7VK | https://github.com (canonical URL/revision must be confirmed) | GPL/LGPL terms must be checked at exact revision; no import until confirmed |
| DwarFS | https://github.com/mhx/dwarfs | Mixed licensing by component; use only individually cleared reader/writer portions |
| Vulkan-Loader | https://github.com/KhronosGroup/Vulkan-Loader | Apache-2.0; compatible in principle; audit dependencies and Apple platform support |
| shaderc | https://github.com/google/shaderc | Apache-2.0; compatible in principle; audit glslang/SPIRV-Tools and all dependencies |
| Vulkan-ValidationLayers | https://github.com/KhronosGroup/Vulkan-ValidationLayers | Apache-2.0; compatible in principle; primarily development tooling, not assumed runtime |
| Vulkan-Tools | https://github.com/KhronosGroup/Vulkan-Tools | Apache-2.0; compatible in principle; tooling/platform review |
| Vulkan-Headers | https://github.com/KhronosGroup/Vulkan-Headers | Apache-2.0; compatible in principle |
| glslang | https://github.com/KhronosGroup/glslang | Mixed/Apache-2.0 variants; select exact files and notices |
| MoltenVK | https://github.com/KhronosGroup/MoltenVK | Apache-2.0; compatible in principle; audit SPIRV-Cross, SPIRV-Tools, cereal and all linked dependencies |
| SPIRV-Cross | https://github.com/KhronosGroup/SPIRV-Cross | Apache-2.0; compatible in principle |
| SPIRV-Tools | https://github.com/KhronosGroup/SPIRV-Tools | Apache-2.0; compatible in principle |
| Mesa / Turnip / Zink / Softpipe / LLVMpipe / Lavapipe | https://gitlab.freedesktop.org/mesa/mesa | Mixed; admit only individually licensed files and complete dependency closure |
| virglrenderer | https://gitlab.freedesktop.org/virgl/virglrenderer | MIT project code; Mesa-derived files and EGL/GLES/libepoxy dependencies need review |
| MIR | https://github.com/vnmakarov/mir | MIT; compatible in principle |
| QBE | https://c9x.me/compile/ | MIT; compatible in principle |
| sljit | https://github.com/zherczeg/sljit | BSD-2-Clause; compatible in principle |
| AsmJit | https://github.com/asmjit/asmjit | zlib; compatible in principle |
| Capstone | https://github.com/capstone-engine/capstone | BSD-style core; audit per-file exceptions and exclude unrelated Apache-only bindings unless independently cleared |
| Keystone | https://github.com/keystone-engine/keystone | GPL-2.0-or-later; compatible where exact files are GPL-2.0-or-later, but audit all bundled components |
| blink | https://github.com/jart/blink | ISC; compatible in principle |
| libjit | https://gitlab.com/gnu libjit | LGPL-3.0-or-later; compatible subject to LGPL obligations |
| lightrec | https://github.com/pcercuei/lightrec | GPL-2.0-or-later; compatible where exact source is GPL-2.0-or-later |
| libdrc | https://github.com (canonical URL/revision must be confirmed) | Licence/repository identity must be verified before import |
| Musashi | https://github.com/kstenerud/Musashi | MIT; compatible in principle |
| uruntime | https://github.com (canonical URL/revision must be confirmed) | Linux AppImage-only reference; no iOS backend claim |
| WinNative/Bannerlator Android runtime references | See Plus README | Android-only; do not vendor until canonical URLs, licences and selected files are verified |
| StikDebug | https://github.com (canonical URL/revision must be confirmed) | AGPL-3.0-family; excluded from combined app under this policy |
| StikJIT | https://github.com (canonical URL/revision must be confirmed) | MPL-2.0; separate-file distribution may be possible, but no source reuse until file-level and secondary-licence review |
| Steam client, Steamworks and commercial games | Proprietary upstream content | Never vendor; user-supplied/external only |

**Important:** this is a source-discovery register, not a claim that every candidate is downloaded, cleared, built or integrated. Unknown/canonical URLs above are explicit blockers, not permission to guess a repository.

## Madeira inventory and licence boundaries

Source project: https://github.com/willfaust/Madeira  
Primary project licence: GPL-3.0-or-later, with the adopted Madeira Converter Exception in [LICENSE-EXCEPTION.md](https://github.com/willfaust/Madeira/blob/main/LICENSE-EXCEPTION.md). The exception applies only to copyright controlled by Madeira authors and must travel with the covered code; it does not relicense third-party dependencies or Apple proprietary libraries.

The Madeira root repository pins these forks as git submodules (the submodule commit IDs are from its main tree):

| Submodule | Exact pinned commit | Source | Licence boundary |
|---|---|---|---|
| FEX | `1dc6ed4932bd231df1c53dd7b8043ffdee0ac34a` | https://github.com/willfaust/FEX | Upstream FEX portions MIT; Madeira-authored modifications GPL-3.0-or-later + exception; nested rpmalloc retains 0BSD upstream portions and GPL-3.0-or-later Madeira modifications |
| DXMT | `3d62913b75fb8b21ad6494f9d9f9853b19d9a014` | https://github.com/willfaust/dxmt | Upstream portions MIT; Madeira changes GPL-3.0-or-later + exception; D3D9/DXSO frontend includes separately licensed LGPL-2.1-or-later work |
| Madeira Dock | `67780ba92e60dbfac4fe80eaf2ce34b9ea1a1c60` | https://github.com/willfaust/madeira-dock | GPL-3.0-or-later + exception; third-party LLVM/MinGW notices remain separate |
| Wine | `ddf92babc5ba71f4586cc4713f5a8eb39f63d39b` | https://github.com/willfaust/wine | Madeira's documented LGPL branch is LGPL-2.1-or-later; do not substitute an earlier GPL-converted branch or assume all Wine-derived files share one licence |

Additional Madeira components listed in its own licensing documents include LLVM (Apache-2.0 with LLVM exception), GnuTLS (LGPL-2.1-or-later), Nettle/Hogweed/GMP (LGPL-3.0-or-later choice), FFmpeg (LGPL-2.1-or-later build with GPL/nonfree/version3 disabled), fmt (MIT), xxHash (BSD-2-Clause), Cephes (permissive), SoftFloat (BSD-3-Clause), Zstandard decoder (BSD-3-Clause selection), Mesa (mixed permissive file set), MoltenVK/SPIRV-Cross/SPIRV-Tools (Apache-2.0), cereal (BSD-3-Clause), vkd3d-proton (LGPL-2.1-or-later), dxil-spirv/dxbc-spirv (MIT), LuaJIT (MIT), and Apple Metal Shader Converter (proprietary Apple terms). Every component must be rechecked against the exact pinned tree and build configuration before import.

### Madeira import decision

- **Eligible for evaluation:** Madeira-authored GPL-3.0-or-later code (with its exception and author scope intact), MIT/BSD/ISC/zlib components, Apache-2.0 components, and LGPL components when all corresponding-source, notice and relinking obligations can be satisfied.
- **Do not combine or vendor as GPL-3.0 code:** Apple's proprietary Metal Shader Converter binary/agreement material; Microsoft proprietary DXIL validator; Valve proprietary Steam client/Steamworks/game content; any AGPL-only helper; and any unverified source.
- **Keep individually licensed:** LGPL Wine and D3D9 portions, LGPL FFmpeg/GnuTLS/Nettle/Hogweed/GMP, Apache-2.0 LLVM/MoltenVK/SPIRV components, and all other separately licensed dependencies. Do not relabel them GPL-3.0.
- **Do not import wholesale:** Madeira's 1,809-entry repository includes binary frameworks, build outputs/resources, a proprietary converter, nested third-party code and platform-specific submodules. Import only selected source files and exact submodule snapshots after file-level provenance and dependency review. Its iOS-specific forks may be useful, but source presence is not proof the build is compatible with this project's target or architecture.
- **No implied permission:** the Converter Exception is not transferable to code whose copyright is held by upstream contributors. Preserve the exception only for the Madeira-authored portions to which it applies.

## QEMU and other GPL-2-only boundaries

QEMU is not admitted into the combined GPL-3.0-only application in this fork. Its project-level licence is GPL-2.0-or-later but the tree contains GPL-2.0-only files and separately licensed dependencies. Retain only isolated audit/build references and the explicit runtime exclusion notice; do not link, bundle or release the QEMU runtime in this app. A future QEMU subset requires an exact file/object inventory proving that every included file is GPL-3.0-compatible or separately licensed, plus dependency, firmware, notices and corresponding-source review. Do not delete unrelated working application code simply because a QEMU workflow or audit script exists.

## Vendor admission checklist

Before adding any upstream files:
1. Record canonical repository URL, immutable full commit SHA, submodule SHAs and archive SHA-256.
2. Enumerate every imported file, generated input, patch, tool, resource, firmware item and transitive build/link dependency.
3. Record SPDX expressions per file; preserve original copyright, modification, patent and licence notices.
4. Reject unknown terms and incompatible files; do not infer a root licence for nested files.
5. Preserve LGPL relinking/corresponding-source obligations and any GPL additional permissions exactly within their scope.
6. Keep vendor snapshots out of application targets until the source closure, Apple SDK build, tests and runtime acceptance pass.
7. Update `manifest.json`, `LOCK.json`, REUSE metadata and third-party notices in the same change. Never describe a source snapshot as integrated or device-tested without evidence.

This register does not constitute legal advice or a release approval. Distribution of the assembled app should receive qualified review where licence boundaries, exceptions, LGPL relinking or proprietary system libraries are uncertain.
