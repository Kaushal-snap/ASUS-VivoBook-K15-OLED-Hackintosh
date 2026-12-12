# KL-TAHO Phase 27 — macOS 27 Golden Gate Feasibility

**Research opened:** 2026-11-20  
**Target hardware:** ASUS VivoBook K15 OLED K513EA/X513EA, Intel Core i5-1135G7 (Tiger Lake-U), Intel Iris Xe 80 EU (PCI ID 8086:9A49), OpenCore.  
**Target OS:** macOS 27 Golden Gate.  
**Mode:** Read-only research. No EFI, ACPI, SSDT, OpenCore config, NMXGPU, NMXAccel, NVRMAGDC, or NVMTLDriver files changed.

## Executive finding

**Native macOS 27 boot on this Intel Tiger Lake laptop is currently a no-go based on Apple's published compatibility boundary.** Apple's macOS 27 compatibility list and upgrade instructions state that macOS 27 supports Apple-silicon Macs (M-series and A-series). The ASUS laptop is x86_64 Intel hardware and is not an Apple-silicon Mac. OpenCore is a boot manager/configuration layer; it does not emulate an ARM CPU or translate an ARM64 kernel into x86_64 instructions.

This is a platform/CPU architecture blocker, not an Iris Xe driver problem. Changing SMBIOS, CPUID spoofing, SecureBootModel, boot arguments, or GPU device properties cannot by itself bridge an ARM64-vs-x86_64 instruction-set boundary.

The public evidence reviewed here establishes Apple's supported platform boundary. A definitive binary-level statement about every macOS 27 kernel/boot component still requires inspecting a legally obtained macOS 27 installer/kernel collection; no such installer or kernel binary was available in this research session. Do not describe binary-level inspection as completed.

## Initial compatibility matrix

| Workstream | Finding | Status |
|---|---|---|
| CPU / kernel architecture | Intel i5-1135G7 is x86_64; Apple lists macOS 27 for Apple-silicon Macs only. No native supported boot route identified. | **Blocker — high confidence** |
| OpenCore boot chain | OpenCore can configure/chainload supported boot paths; it is not a CPU ISA emulator. A config spoof cannot make an Intel CPU execute ARM64 kernel code. | **No direct workaround identified** |
| Rosetta | Rosetta translates Intel applications for Apple-silicon hosts; it is not an ARM-to-x86 kernel translator and does not make an Intel laptop a macOS 27 host. | **Not applicable to native boot** |
| Iris Xe 80 EU | Existing Tiger Lake graphics research is valuable for Tahoe and future porting only if a compatible x86_64 OS kernel existed. It cannot overcome the CPU/kernel boundary. | **Conditional / research only** |
| NMXGPU / NMXAccel / NVRMAGDC / NVMTLDriver | Preserve the known-working stack. No macOS 27 compatibility has been demonstrated. | **Untested on 27; untouched** |
| Virtualization / emulation | Full ARM machine emulation on x86 is a separate theoretical experiment, not a native Hackintosh install. No usable macOS 27 guest, GPU acceleration, or performance result is established. | **Research-only, low feasibility** |
| Practical stable path | Keep the current supported Intel macOS baseline (Tahoe/Sequoia as installed) and isolate Phase 27 experiments from the production EFI. | **Recommended** |

## Upstream research ledger

### 1. JulioNectar / Hackintosh-XPS13Plus-IrisXe-Tahoe

- Repository: https://github.com/JulioNectar/Hackintosh-XPS13Plus-IrisXe-Tahoe
- Latest inspected commit: `24450b476d7ca025b83c85d7b8362caf3234d2f2` (2026-11-03), authored by JulioNectar; message records rebuilt NootedGreen with XE-PORTGUARD, PWM-less XE-AUXBL and real-TGL 0x114c handling.
- Project target: Dell XPS 13 Plus 9320, i7-1360P Raptor Lake-P, 8086:A7A0, macOS Tahoe 26.7.1 build 25G241.
- Relevant sources inspected: `README.md`, `CHANGELOG.md`, `docs/STATUS.md`, `docs/INSTALL.md`, `docs/KERNEL-PATCHES.md`, `docs/METAL.md`.
- Important hardware overlap: project docs describe Tiger Lake driver 16.0.32 and report 80-EU topology work; README also references a native Tiger Lake i5-1135G7 80-EU result. This is useful evidence for the GPU stack, not evidence for macOS 27 CPU bootability.
- Driver/OS coupling: kernel patches target AppleIntelTGLGraphics 16.0.32 and Tahoe IOAcceleratorFamily2 build 25G241. User-space Metal adapter bridges Tahoe's private Metal ABI to the older driver. These patches must not be presumed compatible with macOS 27.
- License: repository API reports `NOASSERTION`; its README states it derives its NootedGreen portion from the Thou Shalt Not Profit License 1.0. Verify per-file notices before adapting or redistributing.
- KL-TAHO adaptation: **research reference only**. No source or binary adopted in this phase.

### 2. sgiammori / NootedGreen

- Repository: https://github.com/sgiammori/NootedGreen
- Inspected commit: `95f81898be65cb9f7b3d370ca78054be4cc8a62d` (2026-05-23, message: V212 add).
- Author/maintainer shown by repository: sgiammori / sgiammoriPT.
- Scope: Lilu plugin for Intel iGPU acceleration through Tiger Lake driver spoofing; repository status describes active work on scheduler, context submission and GPU reset stability.
- License: Thou Shalt Not Profit License 1.0. Derivative works must retain attribution and carry the same license under its distribution conditions.
- KL-TAHO adaptation: **no adaptation**. Do not copy patches without matching exact macOS build, source revision, and hardware evidence.

### 3. b00t0x / WhateverXe

- Repository: https://github.com/b00t0x/WhateverXe
- Latest inspected commit: `f26a36880c49ea1063393d943527808c0f38feca` (2026-11-17), signed merge for WhateverXe 0.8.3; author b00t0x.
- License: BSD-3-Clause (WhateverGreen-derived; preserve copyright and license notices).
- README explicitly lists Tiger Lake-U 48-EU and 80-EU tested hardware and OS coverage through Tahoe 26.7+, not macOS 27.
- KL-TAHO adaptation: **reference only**. The README's stated OS coverage is a hard limit on what can currently be claimed.

### 4. acidanthera / OpenCorePkg

- Repository: https://github.com/acidanthera/OpenCorePkg
- Latest inspected commit: `ebea824880706ac9faa8ee45604245de62be658b` (committer Vitaly Cheptsov, 2026-11-08; commit authored by ilikesn0w).
- License: BSD-3-Clause.
- Scope: OpenCore bootloader. No evidence found that OpenCore provides CPU instruction-set emulation or an Intel-to-Apple-Silicon kernel translation layer.
- KL-TAHO adaptation: **no changes**.

### 5. KL-TAHO device repository

- Repository: https://github.com/Kaushal-snap/ASUS-VivoBook-K15-OLED-Hackintosh
- Inspected HEAD: `e335e1c5e6e89bfdcdb95e668d7adda4daba52c9` (2026-11-17).
- README identifies the exact K513EA, i5-1135G7, Iris Xe, Tahoe 26.7.1, and an owner-reported graphics-accelerated setup.
- Project `AGENTS.md` and existing documentation were inspected. The repository does not currently contain the named `00_MASTER_CHECKPOINT.md`, `00_SESSION_INDEX.md`, or `00_PHASE_STATUS.md` files at its root; the current project docs and Git history were used as available context.
- KL-TAHO adaptation: this document only. No EFI or driver files changed.

## Research conclusions

1. **Do not attempt an ordinary macOS 27 installer boot on the Intel laptop by changing SMBIOS or OpenCore settings.** The published compatibility boundary is Apple Silicon only.
2. **Do not downgrade or replace the working Iris Xe stack for this research.** Graphics driver engineering is downstream of the kernel/CPU architecture gate.
3. **Do not claim Rosetta helps.** Its direction is Intel app → Apple-silicon execution, not ARM kernel → Intel CPU.
4. A QEMU/TCG ARM full-system emulation experiment could be studied separately, but it would not be native Hackintosh, is not verified here, and should not be expected to provide usable Iris Xe acceleration.
5. The practical route for this laptop remains the latest compatible Intel macOS release, with Phase 27 kept as architecture research unless a real x86_64 bootable macOS 27 kernel or a valid supported translation layer is discovered.

## Next research gates

- [ ] Obtain a macOS 27 installer/kernel collection from a legitimate source and inspect Mach-O slices and boot-critical binaries; record hashes and exact build.
- [ ] Inspect kernelcache / BootKernelExtensions.kc architecture and required platform checks. Do not infer this from application binaries.
- [ ] Inspect OpenCore's current boot pipeline limits and confirm no CPU ISA translation feature exists.
- [ ] Inspect Rosetta documentation to distinguish application translation from OS/kernel architecture.
- [ ] Audit macOS 27 GPU frameworks and Intel driver bundle presence only after the architecture gate is understood.
- [ ] Compare the user's preserved NMX stack against macOS 27 framework/ABI changes in an isolated analysis environment; no install or EFI testing.
- [ ] Evaluate QEMU TCG ARM64 macOS feasibility separately, with explicit no-native-boot and no-GPU-acceleration expectations.

## Safety / change record

- EFI modified: **No**
- ACPI / SSDT modified: **No**
- OpenCore config modified: **No**
- NMXGPU / NMXAccel / NVRMAGDC / NVMTLDriver modified: **No**
- Build performed: **No**
- Hardware test performed: **No**
- Research document status: **Initial research checkpoint; architecture blocker identified, binary-level kernel verification pending.**
