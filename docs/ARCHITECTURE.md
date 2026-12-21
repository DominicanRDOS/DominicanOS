# Architecture Overview

**Status:** initial design notes; this document describes direction, not a completed implementation.

## Design goals

Dominican OS aims to be an independent Linux distribution assembled through its own documented build and integration process. It will reuse upstream free and open-source software rather than unnecessarily reimplement mature system components.

## Initial platform

- **CPU architecture:** x86_64 first.
- **Kernel:** upstream Linux, with project-maintained configuration and build integration.
- **Boot and services:** systemd is the current candidate for init and service management.
- **Graphics:** Wayland is the planned display protocol.
- **Desktop:** a project-designed compositor and shell are long-term goals.
- **Filesystem:** ext4 is a reasonable initial target for development images; the final default remains open to testing.
- **Build model:** source-based, version-pinned, and reproducible where practical.

These choices are provisional until validated by working prototypes and documented decisions.

## Layered model

1. **Build infrastructure:** source acquisition, integrity verification, toolchain construction, and reproducible build orchestration.
2. **Kernel and boot:** Linux kernel configuration, initramfs, bootloader integration, and early userspace.
3. **Base system:** C library, essential utilities, system services, device management, and configuration.
4. **Package infrastructure:** package recipes, dependency metadata, repository indexes, signing, and updates.
5. **Graphical platform:** graphics drivers, Wayland compositor, desktop shell, and system applications.
6. **Distribution tooling:** installer, recovery, image generation, testing, and release engineering.

## Upstream and licensing policy

Every third-party component must retain its upstream copyright notices and license. Compatibility must be reviewed before combining or distributing components. The Linux kernel's upstream license remains GPL-2.0-only; the project's GPL-3.0-or-later policy for original code does not change upstream licenses.

## Build and test safety

Initial images should be tested in QEMU/KVM before physical hardware. Build scripts should clearly identify host dependencies, source versions, checksums, outputs, and destructive operations. No build step should modify host partitions without explicit user action.

## Open decisions

The following require prototypes and technical review:

- Cross-toolchain and C library strategy.
- Bootloader and initramfs implementation.
- Package format, repository signing, and rollback model.
- Graphics stack and compositor implementation language.
- Hardware support and release criteria.
