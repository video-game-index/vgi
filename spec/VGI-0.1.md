# Video Game Index (VGI) 0.1 (draft)

**Status:** working draft, 2026-12-26. Anything may change before 1.0. Numbers marked *provisional* are placeholders until they're measured on real hardware.

The key words MUST, SHOULD and MAY are used as in RFC 2119.

## 1. Purpose and scope

VGI is an open standard for HTML5 games that run on living-room consoles and other devices: Raspberry Pi consoles, PCs on any OS, handhelds and phones. It defines:

- **Game Classes:** the expected scale of a game, with recommended budgets.
- **The VGI score:** a performance scale for devices.
- **Interfaces:** the base input a game is built for, plus optional add-ons.
- **The game package and manifest** (`vgi.json`).
- **The runtime API** (`vgi.js`) between a game and the system running it.
- **Rules** for the game lifecycle, permissions, content, saves, accessibility and battery use.

A **runtime** is any system that runs VGI games (for example TVES, a fork, or a browser shell on a PC). A runtime MAY use any operating system and any web engine that provides the features in section 4.

## 2. Game Classes

A game declares one class. A class is a **guideline, not a hard limit**. Checkers warn when a game exceeds its class's budgets, and a developer MAY state a reason (`budgetNotes` in the manifest). Classes are ordered from lightest to heaviest:

| Class | Typical games | Floor device (must run well) | Download | Memory | Rendering guide |
|---|---|---|---|---|---|
| `pocket` | Visual novels, puzzles, card/board games, pixel art | Budget phone or Chromebook, Pi 4 | ≤ 100 MB | ≤ 256 MB | Canvas 2D or WebGL |
| `arcade` | 2D/2.5D action, side-scrollers, shmups | Pi 5, mid-range phone | ≤ 250 MB | ≤ 512 MB | WebGL2, ≤ 10k sprites |
| `classic3d` | PS1 to GameCube/PS2-era 3D | Pi 5 at 720p; Intel Iris Xe laptop at 1080p | ≤ 500 MB | ≤ 1 GB | ≤ 300k triangles, ≤ 500 draw calls per frame |
| `modern3d` | PS3/PS4-era 3D, PBR, streamed levels | Steam Deck; RTX 3050/3060-class PC | ≤ 2 GB | ≤ 3 GB | ≤ 2M triangles, ≤ 2,000 draw calls |
| `showcase` | Photorealistic, large worlds | RTX 4070-class PC with WebGPU | ≤ 10 GB, streamed | `memory64` feature | WebGPU, no fixed cap |

All budgets are *provisional*. The first load (before the title screen is interactive) SHOULD be ≤ 20 MB for `pocket` and `arcade` and ≤ 100 MB for the others.

Floor devices MUST be popular, browser-capable hardware. VGI does not define classes for devices that few people own.

## 3. The VGI score

The VGI score describes how fast a device runs web games. It is measured **in the browser** by the VGI benchmark (not yet defined), so the OS doesn't matter. Only what the web engine delivers counts.

- **Log scale, one decimal place.** Each +1.0 means about **2.5 times** faster.
- **Anchors (provisional):** Raspberry Pi 4 = **0.0**, Raspberry Pi 5 = **1.0**, RTX 5090-class gaming PC ≈ **9**. Scores above 9 are left for future hardware. Devices below 0 (Pi 3, Pi Zero 2 W) are legacy, and no class targets them.
- **Sub-scores:** `cpu` (JS and WASM), `gpu` (WebGL2, and WebGPU where present), `memory` (memory available to a game). Each class sets a minimum for **each** sub-score. Browser games on fast PCs are usually limited by CPU before GPU, so one combined number would hide what matters.
- Class minimums in score terms are to be set once the benchmark exists.

## 4. Required web platform

A runtime MUST provide, and a game MAY rely on:

- HTML5, ES2022 JavaScript, WebAssembly with SIMD
- Canvas 2D, WebGL 1 and WebGL 2
- Web Audio API
- Gamepad API with the `standard` mapping
- IndexedDB and the Origin Private File System, within the quota of the game's class
- Fullscreen; a top-level, landscape, 16:9 viewport (other aspects: section 8)

Optional **features**, which a game declares and a runtime advertises:

| Feature | Meaning |
|---|---|
| `webgpu` | WebGPU works (an adapter is returned and renders), not just listed |
| `wasm-threads` | SharedArrayBuffer and WASM threads (the runtime serves the game cross-origin isolated) |
| `memory64` | WebAssembly memory above 4 GB |
| `4k` | 3840×2160 output |
| `rumble` | Gamepad vibration |
| `players-4` | Four or more controllers at once |
| `mic` | Microphone |
| `camera` | Camera |
| `network` | Internet access to the domains listed in the manifest |

## 5. Interfaces

A game declares one **base interface** it is fully playable with, and any **add-ons** it also supports.

- Base interfaces: `gamepad`, `touch`, `keyboard-mouse`. **Standard VGI games MUST use `gamepad` as the base.** Games with another base are allowed, but runtimes only show them where that input exists.
- Add-ons: `touch`, `keyboard-mouse`, `motion-pointer` (pointing with a motion controller), `mic`, `camera`.

**Gamepad rules** (standard mapping):

- A (button 0) confirms. B (button 1) goes back. Start (button 9) pauses.
- **Home (button 16) belongs to the runtime.** Games MUST NOT act on it.
- Every screen MUST be usable with a D-pad or left stick alone. Mouse and keyboard MUST NOT be required.
- When a controller disconnects during play, the game MUST pause.
- For text entry, games MUST call `vgi.keyboard()` rather than draw their own keyboard.
- On-screen button prompts SHOULD use the runtime's glyph set (`vgi.system.controllerType`).

## 6. Game package and manifest

A game is a zip file (`.vgi`) with `vgi.json` at its root. The schema is in [`schema/vgi-manifest.schema.json`](../schema/vgi-manifest.schema.json). Main fields:

- `vgi` (spec version), `id` (reverse-DNS), `name`, `version`, `entry` (the HTML start page)
- `class`, `interfaces.base`, `interfaces.addons`, `players.min` / `players.max`
- `features` (section 4), `permissions` (section 9), `rating` (section 10), `monetization` (section 11)
- `languages`, `icons` (512×512 icon, 1920×1080 banner), `budgetNotes`

A runtime serves each game from **its own origin**, so a game's storage is separate from every other game's. A runtime MUST NOT load a package whose manifest fails validation.

## 7. Runtime API (`vgi.js`)

Games include `vgi.js` (0BSD). It talks to the runtime through `window.vgiHost` when the runtime provides it, and falls back to plain browser behaviour otherwise, so a game also works in an ordinary browser. Draft API:

| Call or event | Purpose |
|---|---|
| `vgi.ready()` | The game has loaded and the title screen is interactive |
| `vgi.on('suspend')` / `vgi.on('resume')` | Save and pause, or continue (also sent when the page is hidden) |
| `vgi.on('controllers', list)` | Controllers changed, with the player slots assigned |
| `vgi.keyboard(options)` → text | System on-screen keyboard |
| `vgi.save.get(key)` / `vgi.save.set(key, value)` | Per-player save data |
| `vgi.player` | The current player profile (name, avatar, language) |
| `vgi.system` | Language, controller type, accessibility settings, `childSafe`, score, features |
| `vgi.quit()` | Return to the runtime's menu |

## 8. Display and audio

- The base viewport is 16:9. Games MUST keep important content inside a **5 % safe area** on each edge, because TVs overscan. Other aspect ratios SHOULD letterbox or adapt.
- Text MUST be readable from a sofa: at least 24 px at 1080p (scaled to the viewport).
- Games SHOULD aim for about **−16 LUFS** integrated loudness, so every game plays at about the same volume as the menu (*provisional*).
- Audio MUST stop on `suspend`.

## 9. Permissions, privacy and security

- The manifest lists every **network domain**, plus `mic` and `camera` if used. A runtime MUST block anything not listed.
- Games MUST NOT track players or send personal data without consent shown through the runtime.
- No pop-ups, new windows, or browser permission prompts.
- Packages SHOULD be signed by the store, with content hashes. Runtimes SHOULD apply a strict content security policy.

## 10. Content rating and child-safe mode

- `rating.descriptors` lists content: `violence`, `blood`, `language`, `sexual`, `fear`, `gambling-like`, `user-chat`, `user-content`, `online`. Each has a level (`none`, `mild`, `moderate`, `strong`).
- `rating.regional` MAY carry official ratings (ESRB, PEGI, IARC).
- When `vgi.system.childSafe` is true, the runtime only opens games from stores that vetted them, and those games MUST disable chat, ads, purchases and user-made content.

## 11. Money

`monetization` declares `purchases`, `ads` and `paidRandomItems` (loot boxes) as true or false. Stores MUST show these.

## 12. Saves and players

- Saves are kept **per player profile**. Games MUST NOT assume one player per console.
- Save storage per class (*provisional*): `pocket` 10 MB, `arcade` 50 MB, `classic3d` 200 MB, `modern3d` 1 GB, `showcase` 4 GB.
- Runtimes SHOULD let players export and import saves, so saves move between consoles and forks.

## 13. Lifecycle

- The first frame within 5 s, and `vgi.ready()` within 15 s on the floor device (*provisional*).
- On `suspend`, a game MUST save within 2 s and stop all loops, timers and audio.
- A game MUST work offline unless it declares the `network` feature.

## 14. Accessibility

Games SHOULD offer remappable buttons, subtitles for speech, a text size option, and cues that don't rely on colour alone. Games MUST NOT flash more than 3 times a second (WCAG 2.3.1). Games SHOULD follow `vgi.system.accessibility` (`reduceMotion`, `largeText`, `subtitles`, `highContrast`).

## 15. Battery

On battery-powered devices, and for the "battery friendly" mark on any device:

- Cap at 30 fps unless the game needs more. Games without constant motion SHOULD redraw only when something changes.
- No busy-wait loops. Timers no faster than needed. Wake lock only during play.
- Measured stand-ins (*provisional*): main thread busy under 10 % while idle in a menu.

## 16. Not yet in 0.1

The benchmark and the score's class minimums, the checker and conformance suite, the store catalogue format, online play, achievements, cloud saves, HDR, portrait layouts, asset provenance (AI-generated and licence lists), and versioning rules.
