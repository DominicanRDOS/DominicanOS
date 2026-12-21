# Build workspace

This directory will contain build scripts, configuration templates, and reproducibility metadata for Dominican OS.

## Current status

No build scripts or operating-system binaries have been added yet. The first implementation target is the Linux + BusyBox initramfs prototype described in [the build plan](../docs/BUILD_PLAN.md).

## Workspace rules

- Keep downloaded source archives, extracted sources, build trees, and generated images in a dedicated workspace outside the repository.
- Do not use `sudo` for source builds.
- Do not write images to physical disks.
- Test bootable artifacts in QEMU first.
- Verify upstream signatures or checksums before extracting source archives.
- Record exact versions and build configuration in the repository.

The host distribution is a development environment only; it is not the runtime base of Dominican OS.
