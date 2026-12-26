# Micro Entertainment System (MES): what exists today and a plan

**Names (Graham, 2026-12-26):** the OS is **Television Entertainment System**, short name **TVES** (never "TES"), with the full name used where there's room. The specification is **VGI (Video Game Index)**, and its classes are VGI Game Classes. "MES" in this document means TVES.

# VGI draft notes

Collected from the TVES planning notes (docs/PLAN.md in the tves repo). Here, "MES" means TVES or VGI. Nothing here is final.

## Developer contract (from plan section 3)

**MES Profile (the developer contract):**
- **Tiers (*proposal*):** **T1 Pi 5 4 GB**: WebGL2, 1080p output (720p internal render allowed), 60 fps target, about 1 GB of memory per game. **T2 Pi 4**: WebGL2, 720p, 30 to 60 fps, about 512 MB. **T3 Pi 3 or Zero 2 W**: WebGL1 or 2D canvas only, 720p, about 256 MB. **T0 mini PC**: anything that passes T1, with more headroom.
- **Input:** a gamepad with the standard layout is required. A confirms and B goes back. Start pauses. Home is reserved for the system. Keyboard and mouse can't be required. A game pauses when a controller disconnects. Text entry goes through the system keyboard (`mes.keyboard()`).
- **Screen:** landscape only, with a 5 % safe area for TV overscan and a minimum text size for reading from the sofa.
- **Lifecycle:** a game saves and pauses on an `mes:suspend` event or when the page is hidden. Saves go through `mes.save` or IndexedDB within a set quota.
- **Banned or optional:** WebGPU only as an optional extra, never required. No network unless the manifest says the game is online. No pop-ups, new tabs or permission prompts.
- **Manifest `mes.json`:** id, name, version, entry page, icons and banner, tier, players (min/max), whether it needs the network, storage needed, age rating, MES API version.
- **Tooling:** `mes.js` (a small SDK), a **desktop emulator page** that runs a game at a tier's resolution with the Home overlay and a fake gamepad, `mes-check` (checks the manifest and the rules, then runs a timed benchmark in headless Chromium), and an **AGENTS.md / prompt file** written for AI game developers. AI developers are the main audience, so the rules should be short, testable and machine-readable.
- **Store badges:** Verified (passes on real hardware for that tier), Playable (passes the automated check), Unsupported.


## 10. MES as a base for other systems (Graham, 2026-12-26)

Other people should be able to build their own OS for stronger hardware that still runs MES-compliant games and uses MES web stores, and adds their own services on top. That means splitting MES into three layers:

1. **MES Standard (the spec, versioned):** the MES Profile for games (tiers, input, lifecycle, `mes.json`), the **runtime API** (`mes.js`: save, suspend/resume, system keyboard, Home), and the **store catalogue format**. Any system that implements it is an "MES runtime".
2. **Conformance suite:** the counterpart to `mes-check`. It tests a *runtime*, not a game: API behaviour, input mapping, suspend events, store install flow. Passing it earns an "MES compatible" mark, which needs a trademark and a simple licence for using the mark.
3. **Reference OS:** our Pi image, which is one runtime among many. Vendors can fork it or write their own.

**Extension points for vendors:** extra tiers above T0 (for example "T+ with WebGPU"), their own channels and services in the menu, their own default stores next to the open ones, branding and themes, and vendor presets (the same idea as TVWCS's `core/vendor.py` and VENDORS.md). Their extras must not break the standard. For example, they can't take the Home button away from the system, and they can't block games from other MES stores without telling the user.

**Licensing:** a permissive licence (MIT or Apache-2.0) for the spec, the SDK, the conformance suite and the reference shell, so companies can build on them. The "MES compatible" name and logo are protected by trademark rather than by the code licence.

**Plan impact:** step 2 writes the spec and the runtime API as their own documents from the start, kept separate from the Pi OS code.

## 12. Performance tiers: a log-scale "MES Score" (Graham's idea, 2026-12-26)

Graham's idea: tiers set performance goals based on likely hardware, lower-end Pis are grouped together, "+" marks optional features, and the scale extends up to Windows/Linux PCs (an RTX 3060-class PC in one tier, an RTX 5090-class PC in another). It's like the Windows Experience Index, simplified and on a log scale. This section replaces the T0-T3 tiers in section 3.

- **Measured, not looked up:** a standard benchmark page (`mes-bench`, about 1 to 2 minutes, run once at setup and after updates) measures what games actually get through the browser. Drivers and browser flags matter as much as the chip. For example, Ubuntu on a Pi 5 needed `--disable-gpu`. Every runtime, forks included, runs the same page and reports the result through `mes.js`.
- **Sub-scores:** CPU (JS and WASM, single-core and multi-core), GPU (WebGL2, and WebGPU where present), and memory available to a game. As with WEI, the **overall score is the lowest sub-score**.
- **Log scale:** each +1 point = **twice as fast**. The Pi 5 is fixed at **10** as the reference.
- **Tiers = bands of about 3 points (8× each). Rough GPU placings are guesses from spec sheets, to be measured:**

| Tier | Score | Likely hardware | Target |
|---|---|---|---|
| 1 | 8 to 10 | Pi 4, Pi 5 (Pi 3 and Zero 2 W below the floor: legacy, not targeted) | 720p to 1080p, 30 to 60 fps, WebGL2 |
| 2 | 11 to 13 | Intel N100-class mini PCs, older laptops | 1080p60 |
| 3 | 14 to 16 | Steam Deck class up to an RTX 3060-class PC | 1080p to 1440p at 60+ fps |
| 4 | 17 and up | RTX 4080 or 5090-class PCs | 4K, high refresh |

- **Games declare** a minimum tier (or optional minimum sub-scores) plus "+" features from a short list: `webgpu`, `wasm-threads`, `memory64` (more than 4 GB), `4k`, `rumble`, `4-players`, `mic`. Example: "Tier 2+ webgpu". A store badge is shown only when the system's score and features meet the game's needs.
- **Browser limits on high tiers:** WebGL can't use most of a 5090. WebGPU is needed for Tier 4 to mean much, and WASM memory is limited to 4 GB without memory64. The upper tiers are therefore mostly about WebGPU games.

**WebGL's ceiling and WebGPU tiers (2026-12-26):**
- WebGL has no hard hardware cap, but it's an OpenGL ES 3.0-era API: no compute shaders, one thread sending draw calls, and translation overhead (ANGLE). Games hit CPU and draw-call limits long before a big GPU runs out. A stronger GPU then buys only resolution, frame rate and anti-aliasing, not richer scenes. **Practical ceiling: about RTX 3060 / Steam Deck class, so the top of Tier 3.**
- **Proposal:** Tiers 1 and 2 are WebGL2. Tier 3 is WebGL2, with `+webgpu` optional. **Tier 4 requires WebGPU.**
- WebGPU status: on by default in Chrome on Windows, macOS, ChromeOS and Android. On **Linux it's only partly on**: Intel Gen12+ from Chrome 144, NVIDIA on Wayland from 147, other GPUs behind a flag ([status page](https://github.com/gpuweb/gpuweb/wiki/Implementation-Status), edited 2026-05-28). Not working on the Pi 5. So Linux-based PC runtimes need a GPU allowlist, and `mes-bench` must test WebGPU for real (`requestAdapter` succeeds and renders), not just check whether it's listed.

## 13. Game classes: recommended budgets by kind of game (Graham's idea, 2026-12-26)

**Existing frameworks:** a quick search found nothing aimed at AI-made games. The nearest ideas are hard-capped fantasy consoles (PICO-8, TIC-80), engine quality presets (Unity, Unreal), Android's "performance class" for devices, upload size rules on web game portals, and the studio practice of budgeting for the weakest machine you ship on. MES would be first here.

**Idea:** a game picks a **class** first. The class gives a recommended tier and budgets. Budgets are guidelines, not hard limits. `mes-check` warns when a game goes over its class (for example, "visual novel using 6 GB of memory: is that intended?"), and the developer can override with a stated reason. AGENTS.md tells an AI developer to pick the class before writing code. All numbers are starting guesses to tune after the Pi 5 spike.

| Class | Kinds of game | Rec. tier | Download | Memory | Rendering budget |
|---|---|---|---|---|---|
| **A: Pocket** | Visual novels, puzzles, card and board games, pixel-art retro | 1 | ≤ 100 MB | ≤ 256 MB | Canvas 2D or WebGL. 60 fps on Tier 1 |
| **B: Arcade** | 2D/2.5D action, side-scrollers, shmups, lots of sprites and particles | 1 | ≤ 250 MB | ≤ 512 MB | WebGL2, ≤ 10k sprites |
| **C: Classic 3D** | PS1/N64 up to GameCube/PS2-era looks, small levels | 1 (720p) to 2 (1080p) | ≤ 500 MB | ≤ 1 GB | ≤ 300k triangles and ≤ 500 draw calls per frame, simple lighting |
| **D: Modern 3D** | PS3/PS4-era looks, PBR materials, bigger levels with streaming | 2 to 3 | ≤ 2 GB | ≤ 3 GB | ≤ 2M triangles, ≤ 2,000 draw calls, shadows |
| **E: Showcase** | Photorealistic, large open worlds | 4 (WebGPU) | ≤ 10 GB, streamed | `+memory64` | WebGPU compute, no fixed cap |

- Each class also caps the **first load** (for example ≤ 20 MB before the title screen for A and B), so games start fast on SD cards.
- The store shows class and tier together, for example "Classic 3D · Tier 1".

**Classes instead of tier numbers, plus interfaces (Graham, 2026-12-26):**
- **Public label = class name.** Games say "Classic 3D", and a console says "plays up to Modern 3D". The classes form an ordered ladder (Pocket < Arcade < Classic 3D < Modern 3D < Showcase), so no tier numbers or letters are shown to people.
- **Measured score stays underneath.** The store still needs a number for each console, because genre doesn't set cost: a visual novel with one heavy 3D scene, or a 2D game with 50k particles. `mes-bench` maps a console's score to the highest class it runs, and a game can state a higher minimum than its class default. Tiers 1 to 4 become internal bands only.
- **Interfaces:** each game lists a **base interface** and **add-ons**:
  - Base for the MES standard: **gamepad** (it must be fully playable with one).
  - Add-ons: `touch`, `keyboard-mouse`, `motion-pointer` (Wii-remote-style pointing; written generically, not as a brand), `mic`, `camera`, plus player count.
  - A fork for tablets or PCs may offer games with a different base ("touch base"). The store shows those only on systems that have that input, and they aren't counted as standard MES games.
- Label example: **"Classic 3D · gamepad · + touch, motion-pointer · 1 to 4 players"**.
