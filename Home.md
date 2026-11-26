> Canonical live documentation: [DeepWiki — Personed/xnulinux](https://deepwiki.com/Personed/xnulinux).
> This GitHub Wiki is a snapshot mirror generated from DeepWiki on 2026-11-26; the live DeepWiki may be newer.


# Overview

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.github/workflows/modules.yml](https://github.com/Personed/xnulinux/blob/main/.github/workflows/modules.yml)
- [LICENSE](https://github.com/Personed/xnulinux/blob/main/LICENSE)
- [README.md](https://github.com/Personed/xnulinux/blob/main/README.md)
- [docs/images/desktop.jpg](https://github.com/Personed/xnulinux/blob/main/docs/images/desktop.jpg)
- [docs/images/macos-and-linux.jpg](https://github.com/Personed/xnulinux/blob/main/docs/images/macos-and-linux.jpg)
- [docs/images/safari-github.jpg](https://github.com/Personed/xnulinux/blob/main/docs/images/safari-github.jpg)
- [docs/images/safari-kernel-org.jpg](https://github.com/Personed/xnulinux/blob/main/docs/images/safari-kernel-org.jpg)
- [docs/images/safari-xnu.jpg](https://github.com/Personed/xnulinux/blob/main/docs/images/safari-xnu.jpg)

</details>



xnulinux is a project enabling macOS userspace to run on Linux through two distinct architecture paths: a direct hosted-kernel path on ARM64, and an experimental QEMU/KVM guest path on x86_64 hardware [README.md:1-11](https://github.com/Personed/xnulinux/blob/main/README.md#L1-L11). On ARM64 hosts, xnulinux builds Apple's open-source XNU kernel and loads it as a kernel module (`xnu.ko`) directly inside a stock, unmodified Linux kernel [README.md:5-9](https://github.com/Personed/xnulinux/blob/main/README.md#L5-L9). 

## Documentation map

See the sidebar or start with [Getting Started and Boot Workflow](Getting-Started-and-Boot-Workflow), [Host Kernel Modules](Host-Kernel-Modules), [Build Pipelines](Build-Pipelines), and [Testing and CI](Testing-and-CI).

## Architecture Map

The system runs macOS processes side-by-side with Linux processes on the same host CPUs [README.md:7-8](https://github.com/Personed/xnulinux/blob/main/README.md#L7-L8). The architecture bridges XNU and Linux using two principal kernel modules: the APSL-licensed `xnu.ko` which hosts the Mach-O kernel collection, and the GPL-licensed `fki.ko` (Foreign Kernel Interface) which handles CPU context, memory carve-outs, faults, and device sharing [README.md:7-8](https://github.com/Personed/xnulinux/blob/main/README.md#L7-L8), [README.md:52-57](https://github.com/Personed/xnulinux/blob/main/README.md#L52-L57).

```mermaid
graph TD
    subgraph "Hosted macOS Userspace"
        A["launchd"] --> B["WindowServer"]
        B --> C["Safari"]
    end
    subgraph "Linux Userspace"
        D["systemd"] --> E["xnulinux-boot.sh"]
    end
    subgraph "Hosted XNU Kernel"
        F["LINUX64MachineLayer"] --> G["linux64_call"]
    end
    subgraph "Host Kernel Modules"
        H["xnu.ko"] -->|fki_*| I["fki.ko"]
    end
    A -.-> F
    G --> H
    I --> J["LinuxKernel"]

    classDef default stroke:#000,fill:#fff;
```
*Figure 1: Architecture overview of xnulinux showing userspace separation and kernel module boundaries.*

Sources: [README.md:5-9](https://github.com/Personed/xnulinux/blob/main/README.md#L5-L9), [README.md:48-57](https://github.com/Personed/xnulinux/blob/main/README.md#L48-L57)

## Licensing Split

The codebase enforces a strict licensing separation along the boundary between the Linux kernel and the XNU components [LICENSE:1-3](https://github.com/Personed/xnulinux/blob/main/LICENSE#L1-L3)]:

- **GPL-2.0-only**: Covers `fki-ko/`, host-side control scripts, tooling, and test runners [LICENSE:4](https://github.com/Personed/xnulinux/blob/main/LICENSE#L4).
- **APSL-2.0**: Covers `xnu-ko/`, `xnu-patches/`, and guest-side drivers (`kexts/`) [LICENSE:6](https://github.com/Personed/xnulinux/blob/main/LICENSE#L6).
- **Proprietary/Module validation**: Verified in CI workflows to ensure `fki.ko` reports as `GPL` and `xnu.ko` maintains its required proprietary tag [.github/workflows/modules.yml:30-31](https://github.com/Personed/xnulinux/blob/main/.github/workflows/modules.yml#L30-L31).

Sources: [.github/workflows/modules.yml:28-31](https://github.com/Personed/xnulinux/blob/main/.github/workflows/modules.yml#L28-L31), [LICENSE:1-11](https://github.com/Personed/xnulinux/blob/main/LICENSE#L1-L11)

## Repository Layout and Child Pages

The repository contains separate directories for the hosting modules, machine-layer patches, virtual device drivers, graphics stacks, and runtime tools [LICENSE:4-10](https://github.com/Personed/xnulinux/blob/main/LICENSE#L4-L10). Detailed information regarding user setup, building workflows, and structural layouts are maintained in the dedicated child pages:

- For initial build instructions, carve-out configuration, and systemd integration, see [Getting Started and Boot Workflow](Getting-Started-and-Boot-Workflow).
- For a comprehensive directory-by-directory guide and SPDX compliance validation, see [Repository Layout and Licensing](Repository-Layout-and-Licensing).

Sources: [README.md:1-11](https://github.com/Personed/xnulinux/blob/main/README.md#L1-L11), [LICENSE:1-10](https://github.com/Personed/xnulinux/blob/main/LICENSE#L1-L10)
