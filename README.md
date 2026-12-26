# VGI: Video Game Index

An open specification for HTML5 games that run on TV consoles and other living-room systems. It covers:

- **Game Classes:** recommended budgets by kind of game (Pocket, Arcade, Classic 3D, Modern 3D, Showcase).
- **The index score:** a log-scale performance score measured in the browser. Each +1 is twice as fast, and a Raspberry Pi 5 scores 10.
- **Interfaces:** gamepad as the base, plus add-ons (touch, keyboard and mouse, motion pointer, and others).
- **The game manifest, the runtime API and the store catalogue format.**
- **Compatibility tests** for games and for systems.

Any OS with a compatible web engine can implement VGI. [TVES](https://github.com/video-game-index/tves) is the reference system.

**Status:** early draft, no spec text yet. See [docs/DRAFT.md](docs/DRAFT.md).

## Licence

- **The specification** (documents in this repository) is under the [Community Specification License 1.0](LICENSE). Anyone may implement VGI, including in closed and commercial products. Contributors make a patent promise to implementers.
- **Code meant to ship inside games** (the runtime library, schemas, examples and tests, once added) is under [0BSD](LICENSES/0BSD.txt), so games can bundle it with no notice required.
- Neither licence grants rights to the VGI or TVES names, logos or compatibility marks.
