# First Bootable Prototype Plan

**Status:** Planned; implementation has not started.

## Objective

Build the first independently assembled Dominican OS prototype for x86_64 and boot it in QEMU. The prototype is a learning milestone, not a daily-use operating system.

## Prototype 0.1: Linux + BusyBox initramfs

The first milestone deliberately keeps the system small:

1. Obtain pinned upstream Linux and BusyBox source releases.
2. Verify each source archive against its upstream checksum or signature before extraction.
3. Build an x86_64 Linux kernel using a tracked, minimal configuration.
4. Build BusyBox for the same target architecture.
5. Assemble a minimal initramfs containing BusyBox, required device nodes/directories, and an `/init` script.
6. Boot the kernel and initramfs in QEMU, without writing to a physical disk.
7. Confirm that the virtual machine reaches a shell and can shut down cleanly.

BusyBox init is temporary for this first bring-up. It is not a decision to abandon the project's planned systemd direction.

## Build environment

- Development host: a Linux x86_64 machine.
- Current development workstation: CachyOS, used only as the build host.
- Build output: a dedicated project workspace under the user's home directory.
- Test target: QEMU x86_64 virtual machine.
- No repartitioning, formatting, bootloader installation, or writes to the host's disks.

The resulting image must not depend on CachyOS packages at runtime. Host packages are build and test tools only.

## Reproducibility and safety requirements

- Pin exact upstream versions; do not build from moving branches such as `master` or `main`.
- Record source URLs, versions, archive hashes, compiler versions, and build commands.
- Never invent checksums. Obtain them from upstream release metadata and verify them locally.
- Keep generated files outside the source tree where practical.
- Use a clean, dedicated build directory and fail scripts on errors.
- Do not run build scripts with `sudo`.
- Do not run destructive disk commands.
- Keep the first boot test inside QEMU.
- Document any patches and their reasons.

## Acceptance criteria

Prototype 0.1 is complete only when all of the following are demonstrated:

- Kernel and BusyBox were built from verified source archives.
- The initramfs contains the expected minimal userspace.
- QEMU starts the kernel and reaches the Dominican OS prototype shell.
- The shell displays a clear prototype identification string.
- The build notes identify exact versions and reproducible steps.
- The host system and physical disks remain unchanged.

## Later milestones

After the first successful boot:

1. Replace temporary bring-up shortcuts with a maintainable base userspace.
2. Integrate systemd as the system service manager, as planned for the long-term architecture.
3. Establish a source-based package build and package format.
4. Add graphics stack and Wayland support.
5. Begin the independent desktop compositor and shell.

These are future goals, not current capabilities.
