# VGI: Video Game Index

An open specification for HTML5 games that run on TV consoles and other living-room systems. It covers:

- **Game Classes:** recommended budgets by kind of game (Pocket, Arcade, Classic 3D, Modern 3D, Showcase).
- **The index score:** a log-scale performance score measured in the browser. Pi 4 = 0, Pi 5 = 1, high-end gaming PC ≈ 9 (provisional).
- **Interfaces:** gamepad as the base, plus add-ons (touch, keyboard and mouse, motion pointer, and others).
- **Runtime types:** web (the default), Flatpak and Windows.
- **The game manifest, the runtime API and the store catalogue format.**
- **Compatibility tests** for games and for systems.

Any OS with a compatible web engine can implement VGI. [TVES](https://github.com/video-game-index/tves) is the reference system.

**Status:** [VGI 0.2 draft](spec/VGI-0.2.md), with the manifest [schema](schema/vgi-manifest.schema.json) and an [example](schema/example.vgi.json). For AI game developers: [AGENTS.md](AGENTS.md). Background notes: [docs/DRAFT.md](docs/DRAFT.md).

## Licence

- **The specification** (documents in this repository) is under the [Community Specification License 1.0](LICENSE). Anyone may implement VGI, including in closed and commercial products. Contributors make a patent promise to implementers.
- **Code meant to ship inside games** (the runtime library, schemas, examples and tests, once added) is under [0BSD](LICENSES/0BSD.txt), so games can bundle it with no notice required.
- Neither licence grants rights to the VGI or TVES names, logos or compatibility marks.
