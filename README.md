# Dominican OS

**An independent, open-source Linux operating system built in the Dominican Republic.**

Dominican OS is a source-based operating system project with an ambitious goal: build an independent Linux distribution with its own system integration, package management, and desktop experience. Development is public so that the community can inspect the work, follow decisions, and contribute.

> **Status: Early development.** Dominican OS is not yet a bootable or installable operating system. The repository currently contains project documentation; implementation milestones will be announced as they become real and testable.

## Vision

We want to build an operating system that is:

- **Independent:** its own distribution and build infrastructure, not a rebranded existing distribution.
- **Open:** source code, design decisions, and progress developed in public.
- **Source-based:** assembled from upstream source code through documented, repeatable builds.
- **Integrated:** designed as a coherent system, including original package-management and desktop experiences.
- **Community-oriented:** accessible to contributors, testers, and learners.

Independence does not mean rewriting every component. Dominican OS will build on established free and open-source projects, including the Linux kernel, while maintaining its own integration, configuration, build process, and user experience.

## Initial technical direction

| Area | Direction |
| --- | --- |
| Initial architecture | x86_64 |
| Kernel | Linux, from upstream source |
| Init and service manager | systemd (planned) |
| Display protocol | Wayland (planned) |
| Desktop environment | Original Dominican OS desktop (planned) |
| Build model | Source-based and reproducible (planned) |
| Package management | Project-designed tooling (planned) |

These are initial plans, not implemented features. Technical decisions may change as prototypes, testing, and community review provide evidence.

## Development roadmap

1. **Foundation:** define project policies, source layout, build principles, and development environment.
2. **Bootstrap:** build a reproducible toolchain and minimal root filesystem.
3. **First boot:** integrate a Linux kernel and boot a minimal image in a virtual machine.
4. **System services:** add essential libraries, utilities, device management, and service supervision.
5. **Packages:** design package metadata, recipes, repositories, and safe update workflows.
6. **Desktop:** develop an original Wayland compositor, shell, and core applications.
7. **Distribution:** build installation, recovery, release, and update infrastructure.

See [ROADMAP.md](ROADMAP.md) for milestone details.

## Repository structure

The repository will evolve as implementation begins. This is the intended organization:

```text
DominicanOS/
├── kernel/                 # Kernel configuration and build integration
├── toolchain/              # Compiler and toolchain build definitions
├── core/                   # Base system and essential utilities
├── libraries/              # System libraries and dependencies
├── services/               # System services and configuration
├── package-manager/         # Package tooling, recipes, repository metadata
├── desktop/
│   ├── compositor/         # Wayland compositor
│   └── shell/              # Desktop shell and user experience
├── applications/           # First-party applications
├── installer/              # Installation and recovery tools
├── build/                  # Build orchestration
├── tests/                  # Automated and hardware tests
└── docs/                   # Architecture and contributor documentation
```

Directories will be added when they contain real work; this tree is a design target, not a claim that these components already exist.

## Contributing

Contributions are welcome, including documentation, research, design proposals, testing, and code. Please read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request.

For security-sensitive reports, follow [SECURITY.md](SECURITY.md) instead of posting details publicly.

## Licensing

Original code authored for Dominican OS is intended to be licensed under **GNU GPL version 3 or, at your option, any later version (GPL-3.0-or-later)**. Third-party components retain their own licenses and copyright notices. In particular, the upstream Linux kernel is licensed under GPL-2.0-only; this project does not change that license.

See [LICENSE](LICENSE) for the project licensing notice. Do not assume that one license applies to every third-party file.

## Project identity

Dominican OS is an independent community project originating in the Dominican Republic. The name describes the project's origin and does not imply government affiliation or endorsement.

---

**Build openly. Build carefully. Build together.** 🇩🇴
