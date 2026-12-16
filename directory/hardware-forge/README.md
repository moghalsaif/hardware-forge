# Hardware Forge (directory edition)

Hardware Forge helps Claude design parts and assemblies, check fit and motion, and trace changes across CAD, electronics, simulations and test results.

This folder is the edition listed in the Claude plugin directory. It contains the three skills and the reference guides. The CAD, PCB, fit and simulation tooling the skills call (Python scripts, fixtures and examples) lives in the full repository: https://github.com/moghalsaif/hardware-forge

## Skills

- `engineer-subsystem`: design or revise parts, assemblies and PCBs, test fit and motion, and use simulation results to guide changes.
- `verify-engineering-design`: independently check requirements, fit, motion and supplied analysis results.
- `prepare-engineering-handoff`: package a reproducible delivery for a reviewer, supplier or teammate.

## Using the toolkit

To run builds and checks, get the full toolkit by following the setup section of the repository README, then tell Claude where it is. The skills never download or install it on their own. Without the toolkit, the skills still guide design reviews, fit reasoning, handoffs and procurement planning from your own files.

## Data handling

The skills work on files in your project folder. They do not contact any service. Purchases, uploads and messages to suppliers happen only with your explicit approval.

## Credits and license

Hardware Forge is a Claude adaptation of Tony Loehr's Physical Engineering plugin, licensed under Apache-2.0. See [NOTICE.md](NOTICE.md), [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) and [LICENSE](LICENSE).
