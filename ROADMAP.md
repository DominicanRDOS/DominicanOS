# Dominican OS Roadmap

This roadmap describes intended milestones. It is not a statement that the listed work is already implemented. Milestones will be marked complete only when there is a reproducible result and supporting documentation.

## 0. Project foundation — in progress

- [x] Publish the project repository.
- [x] Establish the initial project vision and public development principles.
- [x] Document the initial technical direction.
- [ ] Finalize contribution and licensing workflows.
- [ ] Establish issue labels, release conventions, and decision records.

## 1. Build environment — planned

- [ ] Define a reproducible host build environment.
- [ ] Select and pin initial upstream source versions.
- [ ] Document compiler, binutils, and C library decisions.
- [ ] Create scripts that verify source checksums and signatures.
- [ ] Produce a repeatable cross-toolchain build.

## 2. Minimal bootable system — planned

- [ ] Build a minimal root filesystem.
- [ ] Build and configure an upstream Linux kernel.
- [ ] Create an initial initramfs and boot flow.
- [ ] Boot the image in QEMU/KVM.
- [ ] Document serial logs, known limitations, and reproduction steps.

## 3. Core operating system — planned

- [ ] Integrate essential system libraries and utilities.
- [ ] Add device and service management.
- [ ] Establish system configuration conventions.
- [ ] Add automated smoke tests and image validation.

## 4. Package infrastructure — planned

- [ ] Define package metadata and dependency semantics.
- [ ] Implement package creation and verification.
- [ ] Design repository indexes and signing.
- [ ] Implement safe install, upgrade, and rollback behavior.

## 5. Desktop environment — planned

- [ ] Prototype a Wayland compositor.
- [ ] Define the desktop shell interaction model.
- [ ] Establish a visual design system and accessibility goals.
- [ ] Build core desktop utilities and settings.

## 6. Distribution engineering — planned

- [ ] Create an installer and recovery environment.
- [ ] Establish image reproducibility and release checks.
- [ ] Define update channels and security response procedures.
- [ ] Publish the first experimental release only after testing.

## Guiding rule

A milestone is complete only when its code, documentation, and validation evidence are available in the repository. The roadmap will change as engineering discoveries are made.
