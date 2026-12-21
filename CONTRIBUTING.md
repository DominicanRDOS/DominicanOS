# Contributing to Dominican OS

Thank you for your interest in Dominican OS. The project is in early development, so clear documentation, careful research, and small, reviewable contributions are especially valuable.

## Before you start

1. Read the [README](README.md) and [roadmap](ROADMAP.md).
2. Check existing issues and pull requests before starting substantial work.
3. For large changes, open an issue or discussion first so the design can be reviewed.
4. Never assume a planned feature already exists; verify the current code and documentation.

## Ways to contribute

- Improve documentation, spelling, and technical explanations.
- Research hardware compatibility, upstream projects, and licensing.
- Propose architecture changes with clear trade-offs.
- Add tests and reproducible build steps.
- Submit focused code changes when the relevant subsystem exists.

## Pull request guidelines

- Keep each pull request focused on one topic.
- Explain the problem, the approach, and any alternatives considered.
- Include exact commands and environment details for build or test results.
- Add tests or validation steps when practical.
- Update documentation when behavior or project decisions change.
- Do not include generated binaries, secrets, access tokens, private keys, or personal data.
- Preserve upstream copyright and license notices.

## Development safety

Early system components can affect boot and storage. Test experimental builds in QEMU/KVM or another disposable virtual machine before trying them on physical hardware. Do not run destructive disk commands on a host system.

## Licensing

By submitting a contribution, you agree that your contribution is provided under the project's applicable licensing terms: GPL-3.0-or-later for original project code, unless a different license is explicitly stated for the relevant file or component. Third-party code keeps its original license.

## Communication

Be respectful, constructive, and specific. Explain disagreements with technical reasoning. Harassment, discrimination, and personal attacks are not acceptable.
