# Video Game Index (VGI) 0.2 (draft)

**Status:** working draft, 2026-12-27. Changes since 0.1 are listed in section 21. Anything may change before 1.0. Numbers marked *provisional* are placeholders until they're measured on real hardware.

The key words MUST, SHOULD and MAY are used as in RFC 2119.

## 1. Purpose and scope

VGI is an open standard for HTML5 games that run on living-room consoles and other devices: Raspberry Pi consoles, PCs on any OS, handhelds and phones. It defines:

- **Game Classes:** the expected scale of a game, with recommended budgets.
- **The VGI score:** a performance scale for devices.
- **Interfaces:** the base input a game is built for, plus optional add-ons.
- **Runtimes:** web (the default), Flatpak and Windows.
- **The game package and manifest** (`vgi.json`).
- **The runtime API** (`vgi.js`) between a game and the system running it.
- **Rules** for the game lifecycle, permissions, content, saves, accessibility and battery use.

A **runtime** is any system that runs VGI games (for example TVES, a fork, or a browser shell on a PC). A runtime MAY use any operating system and any web engine that provides the features in section 4.

In this document, a *runtime* in the sense of "system that runs games" is called a **console**, and the word **runtime type** names how a game is built (section 16).

## 2. Game Classes

A game declares one class. A class is a **guideline, not a hard limit**. Checkers warn when a game exceeds its class's budgets, and a developer MAY state a reason (`budgetNotes` in the manifest). Classes are ordered from lightest to heaviest:

| Class | Typical games | Floor device (must run well) | Device memory floor | Download | Game memory | Rendering guide |
|---|---|---|---|---|---|---|
| `pocket` | Visual novels, puzzles, card/board games, pixel art | Budget phone or Chromebook, Pi 4 | 2 GB | ≤ 100 MB | ≤ 256 MB | Canvas 2D or WebGL |
| `arcade` | 2D/2.5D action, side-scrollers, shmups | Pi 5, mid-range phone | 2 GB | ≤ 250 MB | ≤ 512 MB | WebGL2, ≤ 10k sprites |
| `classic3d` | PS1 to GameCube/PS2-era 3D | Pi 5 at 720p; Intel Iris Xe laptop at 1080p | 4 GB | ≤ 500 MB | ≤ 1 GB | ≤ 300k triangles, ≤ 500 draw calls per frame |
| `modern3d` | PS3/PS4-era 3D, PBR, streamed levels | Steam Deck; RTX 3050/3060-class PC | 8 GB | ≤ 2 GB | ≤ 3 GB | ≤ 2M triangles, ≤ 2,000 draw calls |
| `showcase` | Photorealistic, large worlds | RTX 4070-class PC with WebGPU | 16 GB | ≤ 10 GB, streamed | `memory64` feature | WebGPU, no fixed cap |

All budgets are *provisional*. The first load (before the title screen is interactive) SHOULD be ≤ 20 MB for `pocket` and `arcade` and ≤ 100 MB for the others.

**Memory.** *Game memory* is the most a game should use at its peak: JavaScript heap, WebAssembly memory, decoded images and audio, and GPU textures and buffers together. *Device memory floor* is the installed memory of the smallest device the class targets. A console MUST report the memory actually available to a game (after the system, the menu and the browser) as `vgi.system.memory.available`, in megabytes. A game SHOULD check it at start-up and lower its quality settings, or tell the player, rather than crash. Checkers measure peak memory during a test run and warn when it exceeds the class budget. Running out of memory crashes a game, while a slow GPU only lowers its frame rate, so memory budgets matter more than any other.

Floor devices MUST be popular, browser-capable hardware. VGI does not define classes for devices that few people own.

## 3. The VGI score

The VGI score describes how fast a device runs web games. It is measured **in the browser** by the VGI benchmark (not yet defined), so the OS doesn't matter. Only what the web engine delivers counts.

- **Log scale, one decimal place.** Each +1.0 means about **2.5 times** faster.
- **Anchors (provisional):** Raspberry Pi 4 = **0.0**, Raspberry Pi 5 = **1.0**, RTX 5090-class gaming PC ≈ **9**. Scores above 9 are left for future hardware. Devices below 0 (Pi 3, Pi Zero 2 W) are legacy, and no class targets them.
- **Sub-scores:** `cpu` (JS and WASM), `gpu` (WebGL2, and WebGPU where present), `memory`. Each class sets a minimum for **each** sub-score. Browser games on fast PCs are usually limited by CPU before GPU, so one combined number would hide what matters.
- **Memory is reported in megabytes, not on the log scale:** `memory.available` (for one game, after everything else) and `memory.total` (installed). A number of megabytes is something a developer can act on.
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
- `runtime` (section 16), `links` (section 17), `licence` (section 18)
- Fields starting with `x-` are reserved for vendor and fork extensions. Consoles MUST ignore `x-` fields they don't understand.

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
| `vgi.system` | Language, controller type, accessibility settings, `childSafe`, score, features, `memory.available` and `memory.total` (MB) |
| `vgi.quit()` | Return to the runtime's menu |
| `vgi.openLink(name)` | Show a link from the manifest's `links` (section 17) |
| `vgi.licence.check()` → status | Whether the player holds a valid licence (section 18) |
| `vgi.system.runtime` | Name and version of the console, so one build can hide web-only UI |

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

## 16. Runtime types

A game declares one runtime type in `runtime.type`. Class and runtime type are independent: a `classic3d` game can be web or Flatpak.

| Type | Requires | Notes |
|---|---|---|
| `web` | A web engine that passes the VGI feature tests (section 4) | **The default.** Only `web` games can carry the "VGI compatible" mark, because only they run on every console |
| `flatpak` | Flatpak on Linux | `runtime.ref` names the Flatpak app, `runtime.base` the frozen Flatpak runtime and version (for example `org.freedesktop.Platform//24.08`), and `runtime.arch` lists `aarch64` and/or `x86_64`. Also called **VGI Native** |
| `windows` | Windows, or Proton on Linux | `runtime.arch` is `x86_64` (or `arm64` for Windows on ARM builds). Consoles without x86 hardware MUST NOT offer `x86_64` builds |

`android` is reserved for a later version. Stores MUST filter by runtime type, processor type and score, so a console never offers a game it can't run.

Native runtime types (`flatpak`, `windows`) follow every rule in this spec that doesn't depend on the web: gamepad rules, classes, rating, money, saves, accessibility and battery. Where they can't use `vgi.js`, stores carry the same information in their catalogue (section 19).

## 17. Full screen, links and leaving the game

- **The console owns the screen.** Web games MUST NOT call the Fullscreen API, and MUST NOT show fullscreen, exit, close or "back to site" buttons. The console always shows games full screen, and Home is the way out.
- Games MUST NOT navigate away, open new windows or tabs, or embed pages from other sites. Consoles block these.
- Games MUST NOT include web-portal ad scripts, "more games" widgets, or "download our app" banners when `vgi.system.runtime` is present.
- Developer links go in the manifest's `links`: `website`, `support`, `donate` and `social` (a list), each an HTTPS URL. The console shows them on the game's store page and in its Home overlay. A game MAY call `vgi.openLink(name)`, and the console then shows the link as a **QR code** to open on a phone, never as a browser on the TV.
- In child-safe mode, consoles MUST hide `donate` and `social` links.

## 18. Licences (optional DRM hooks)

VGI doesn't handle payments. Stores and forks do. VGI only defines optional hooks so that paid games work the same way everywhere:

- A game without a `licence` field is **DRM-free**. Consoles MUST NOT require a licence for it.
- `licence.store` names the store whose signed licence the game needs (an HTTPS origin), and `licence.keyId` names the store's public key.
- A **licence file** is a small JSON document (game id, account id, issue date, optional expiry) signed by the store with Ed25519. The console checks the signature **offline** before launching. Stores MAY set an expiry for rentals or subscriptions, and MUST NOT require an online check for a bought game.
- `vgi.licence.check()` lets a web game ask the console for the result. Native games use the same file through a small library (to be published).
- `licence.encrypted: true` means the package is encrypted for one device, with a key that the console holds. Consoles that can't do this MUST NOT offer such games. This discourages casual copying. It can't stop someone with full access to the device.

The exact file format and the key format are left for a later version.

## 19. Stores and catalogues

- A **VGI web store** serves a catalogue (format to be defined) listing each game's manifest, download URL and price. Payment and accounts are the store's business.
- A **VGI Flatpak store** is an ordinary Flatpak repository whose AppStream metadata carries:
  - `<supports>` or `<requires>` with `<control>gamepad</control>` (or `tv-remote`). Consoles in TV mode MUST list only apps that declare one of these.
  - `<display_length>` covering TV sizes.
  - `<content_rating type="oars-1.1">` for the rating.
  - `<custom>` keys `vgi:version`, `vgi:class`, `vgi:interfaces` (comma-separated) and `vgi:links-donate` and similar.
- Paid Flatpak stores MAY use Flatpak's token-based authenticator for downloads, plus the licence file in section 18 for launches.

## 20. Not yet in 0.2

The benchmark and the score's class minimums, the checker and conformance suite, the web store catalogue format, the licence file and key formats, the `android` runtime type, online play, achievements, cloud saves, HDR, portrait layouts, asset provenance (AI-generated and licence lists), and versioning rules.

## 21. Changes since 0.1

Added runtime types (section 16), the rules on full screen, links and leaving the game (17), optional licence hooks (18), and stores and catalogues including Flatpak stores through AppStream (19). Added device memory floors per class, memory measured in megabytes (`vgi.system.memory`), and peak-memory checks. Added `x-` extension fields and the new API calls `vgi.openLink`, `vgi.licence.check` and `vgi.system.runtime`.
