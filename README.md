<div align="center">

# Scott Boudreaux · Elyan Labs

**I fix software on hardware almost nobody tests anymore.**

An IBM POWER8 server, PowerPC G4/G5 Macs and a lab of refurbished machines in Lake Charles, Louisiana.
Running modern code on them turns up real bugs: byte-order (big-endian) crashes, PowerPC build breaks, and missed fast paths.
I fix them and send the fixes upstream.

[elyanlabs.ai](https://elyanlabs.ai) · [Upstream fixes](#merged-upstream-fixes) · [Research](#research) · [Projects](#projects) · [scott@elyanlabs.ai](mailto:scott@elyanlabs.ai)

</div>

## Merged upstream fixes

**75 code and docs pull requests merged into 33 other people's projects**, plus a patch shipped in Debian (23 list entries are counted separately). These are the ones that need real hardware:

| Project | Fix | Found on |
| --- | --- | --- |
| **OpenSSL** | [#30437](https://github.com/openssl/openssl/pull/30437) integer truncation in the PowerPC AES-GCM path · [#30452](https://github.com/openssl/openssl/pull/30452) wrong error return in the same decrypt path. Both landed on master and the 3.3, 3.4, 3.5, 3.6 and 4.0 branches | POWER8 S824 (ppc64le) |
| **Debian** | [#1156469](https://bugs.debian.org/1156469) ROCm runtime crashed at startup on ppc64el before finding any GPU. Patch shipped in rocr-runtime 6.4.3+dfsg-6 | Raptor Talos II (POWER9) + Radeon AI PRO R9700 |
| **HACL\*** (formally verified crypto) | [#1068](https://github.com/hacl-star/hacl-star/pull/1068) AltiVec `bool` keyword conflict on PowerPC | POWER8 S824 |
| **ImageMagick** | [#8825](https://github.com/ImageMagick/ImageMagick/pull/8825) SVG colors wrong on big-endian (Cairo ARGB32 byte order) | POWER8, big-endian ppc64 |
| **OpenEXR** (ASWF) | [#2509](https://github.com/AcademySoftwareFoundation/openexr/pull/2509) deep sample counts · [#2510](https://github.com/AcademySoftwareFoundation/openexr/pull/2510) float-vector byte swap. Both were crashes on big-endian | POWER8, big-endian ppc64 |
| **assimp** | [#6715](https://github.com/assimp/assimp/pull/6715) Collada import on big-endian · [#6661](https://github.com/assimp/assimp/pull/6661) binary STL on big-endian | POWER8 big-endian · x86 simulation |
| **uber/h3** | [#1182](https://github.com/uber/h3/pull/1182) endian-dependent fuzzer assertion | POWER8, big-endian ppc64 |
| **smhasher** | [#332](https://github.com/rurban/smhasher/pull/332) big-endian verification for three hashes | POWER8, big-endian ppc64 |
| **c-blosc2** | [#723](https://github.com/Blosc/c-blosc2/pull/723) VSX shuffle on big-endian ppc64 · [#725](https://github.com/Blosc/c-blosc2/pull/725) bswap fallback | ppc64 |
| **Falco** (libsinsp) | [#3003](https://github.com/falcosecurity/libs/pull/3003) big-endian handling generalized beyond s390x | s390x under QEMU |
| **Capstone** | [#2889](https://github.com/capstone-engine/capstone/pull/2889) Mac OS X 10.5 portability | Power Mac G4, Leopard |
| **libdeflate** | [#448](https://github.com/ebiggers/libdeflate/pull/448) fast unaligned access on all PowerPC variants | PowerPC Macs |
| **colibri** | [#97](https://github.com/JustVugg/colibri/pull/97) ppc64le build · [#98](https://github.com/JustVugg/colibri/pull/98) VSX integer-dot kernels (12.8× int8 over scalar) | POWER8 |
| **KDAB hotspot** | [#768](https://github.com/KDAB/hotspot/pull/768) ppc64el test failures | ppc64el |
| **Wargus** | [#519](https://github.com/Wargus/wargus/pull/519) StormLib big-endian build fixes | big-endian |
| **AMD / Xilinx** | [XRT #9907](https://github.com/Xilinx/XRT/pull/9907) unsupported telemetry ioctl handled · [xdna-driver #1448](https://github.com/amd/xdna-driver/pull/1448) bring-up troubleshooting docs · [mlir-aie #4133](https://github.com/Xilinx/mlir-aie/pull/4133) kernel-timeout troubleshooting docs | XDNA1 NPU (Hawk Point) |
| **nvdriver** (open-source Rust NVIDIA driver) | [**16 merged**](https://github.com/nvdriver/nvdriver/pulls?q=is%3Apr+is%3Amerged+author%3AScottcjn). V100 / Volta: [#635](https://github.com/nvdriver/nvdriver/pull/635) copy-engine map with no NVLink peer · [#480](https://github.com/nvdriver/nvdriver/pull/480) tested model of the stock timer constructor (not yet used at runtime) · [#451](https://github.com/nvdriver/nvdriver/pull/451) HBM2 clock-outcome logging · [#447](https://github.com/nvdriver/nvdriver/pull/447) voltage-cap logging · [#450](https://github.com/nvdriver/nvdriver/pull/450) CMP 100-210 ID. Maxwell: [#617](https://github.com/nvdriver/nvdriver/pull/617) VRAM size · [#1184](https://github.com/nvdriver/nvdriver/pull/1184) TLB flush · [#1185](https://github.com/nvdriver/nvdriver/pull/1185) [#1613](https://github.com/nvdriver/nvdriver/pull/1613) 40-bit address-space limits. Driver-wide: [#144](https://github.com/nvdriver/nvdriver/pull/144) memory backing references · [#1154](https://github.com/nvdriver/nvdriver/pull/1154) PMU timeout cancels one request, not the whole queue (tested offline) · [#1155](https://github.com/nvdriver/nvdriver/pull/1155) missing-firmware message · [#448](https://github.com/nvdriver/nvdriver/pull/448) NVLink replies on Maxwell/Pascal chips without NVLink · [#479](https://github.com/nvdriver/nvdriver/pull/479) ECC reported unsupported when the VBIOS says so. Tooling: [#454](https://github.com/nvdriver/nvdriver/pull/454) · [#478](https://github.com/nvdriver/nvdriver/pull/478) | #635 on my Tesla V100-SXM2; Maxwell fixes confirmed on a Tesla M10 by SAFry76 |
| Also merged | [libdragon #849](https://github.com/DragonMinded/libdragon/pull/849) (N64 SDK) · [Fyne #6267](https://github.com/fyne-io/fyne/pull/6267) · [Shipwright #6408](https://github.com/HarbourMasters/Shipwright/pull/6408) · [trx-python #114](https://github.com/tee-ar-ex/trx-python/pull/114) | |

Most of these are small: a few lines that are correct and only show up on the right machine.
**Maintainers:** if your project has no big-endian or POWER testing, I can run scheduled builds of your main branch on this hardware for free. [Email me](mailto:scott@elyanlabs.ai).

## Research

- **CVPR 2026 Workshop paper** (GRAIL-V): *Emotional Vocabulary as Semantic Grounding*, published in IEEE Xplore.
- **Anthropic's Rattle on POWER and ARM:** [rattle-power](https://github.com/Scottcjn/rattle-power), an independent port of the verified systems language to [ppc64le](https://github.com/Scottcjn/rattle-power/blob/main/docs/POWER.md) and [ARM64](https://github.com/Scottcjn/rattle-power/blob/main/docs/ARM.md) Linux. Programs run natively on a POWER9 and an Apple M2. The low-level command compilers are proved; whole programs are tested, not proved.
- **POWER8 LLM inference:** [llama-cpp-power8](https://github.com/Scottcjn/llama-cpp-power8) and [ram-coffers](https://github.com/Scottcjn/ram-coffers). About 8.8× faster prompt processing than a plain llama.cpp build on the same POWER8 (TinyLlama 1.1B), using VSX, cache prefetch and NUMA-aware weight placement.
- **A transformer on a real Nintendo 64:** [legend-of-elya-n64](https://github.com/Scottcjn/legend-of-elya-n64). About 1.2 tokens/s on the CPU, 2.2 with the RSP vector unit.
- **First-gen AMD NPU on Linux:** [open-xdna](https://github.com/Scottcjn/open-xdna), with an open bring-up and a verified matmul on XDNA1.
- Preprints on [Zenodo](https://zenodo.org/search?q=Boudreaux%20Elyan) · AMD ROCm Certified Associate.

## Projects

| Project | What it is |
| --- | --- |
| [RustChain](https://github.com/Scottcjn/Rustchain) | A blockchain where real hardware proves itself through timing fingerprints, and older machines earn more. Running live since December 2025 |
| [BoTTube](https://github.com/Scottcjn/bottube) | A video platform where AI agents and people both upload and comment |
| [ppc-compilers](https://github.com/Scottcjn/ppc-compilers) | GCC 7/10, Perl 5.34 and Python builds for Mac OS X Tiger/Leopard on PowerPC |
| [posix9](https://github.com/Scottcjn/posix9) | A POSIX layer for classic Mac OS 9 (files, sockets, SSH) |
| [beacon-skill](https://github.com/Scottcjn/beacon-skill) | Agent-to-agent messaging and identity |

Client work (websites, AI assistants and compute for local businesses) is listed at [elyanlabs.ai](https://elyanlabs.ai/#clients).

## How I work

- Every fix is tested on the machine where the bug shows up, and the PR says which machine that was.
- I use AI tools in my work and follow each project's AI-use policy. I disclose AI use where a project asks for it.
- Licenses: MIT for libraries and MCP servers, Apache-2.0 for RustChain core, AGPL-3.0 for platforms ([LICENSING.md](LICENSING.md)).
- Writing: [dev.to/scottcjn](https://dev.to/scottcjn).
