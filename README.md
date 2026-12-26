# VGI: Video Game Index

An open specification for HTML5 games that run on TV consoles and other living-room systems. It covers:

- **Game Classes:** recommended budgets by kind of game (Pocket, Arcade, Classic 3D, Modern 3D, Showcase).
- **The index score:** a log-scale performance score measured in the browser. Each +1 is twice as fast, and a Raspberry Pi 5 scores 10.
- **Interfaces:** gamepad as the base, plus add-ons (touch, keyboard and mouse, motion pointer, and others).
- **The game manifest, the runtime API and the store catalogue format.**
- **Compatibility tests** for games and for systems.

Any OS with a compatible web engine can implement VGI. [TVES](https://github.com/video-game-index/tves) is the reference system.

**Status:** early draft, no spec text yet. See [docs/DRAFT.md](docs/DRAFT.md). Planned licences: CC BY 4.0 plus a royalty-free patent promise for the spec, and Apache-2.0 for code. Not final yet.
