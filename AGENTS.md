# Building a VGI game: instructions for AI developers

Follow these rules when you make an HTML5 game for VGI runtimes (TVES consoles, PCs, handhelds, phones). Full detail is in [spec/VGI-0.2.md](spec/VGI-0.2.md). VGI 0.2 is a draft.

## Before writing code
1. **Pick a Game Class** (`pocket`, `arcade`, `classic3d`, `modern3d`, `showcase`) from the game's idea, and stay inside its budgets (spec section 2). A visual novel is `pocket`: it should never need gigabytes of memory. Memory budgets matter most, because running out crashes the game. Read `vgi.system.memory.available` at start-up and lower quality instead of crashing.
2. Choose the **base interface**: `gamepad` for standard VGI games. Add `touch` or other add-ons only if you implement them fully.
3. Use `runtime.type: web` unless the game really needs a native engine build (`flatpak` or `windows`).
4. Write `vgi.json` first and validate it against `schema/vgi-manifest.schema.json`.

## Must
- Fully playable with a gamepad (standard mapping): A confirms, B goes back, Start pauses. Every menu works with the D-pad. No mouse or keyboard required.
- Never use the Home button (button 16). It belongs to the system.
- No fullscreen, exit or "back to site" buttons, and never call the Fullscreen API. The console is always full screen.
- No links, redirects, new windows or embedded sites. Put website, support and donation links in `vgi.json` under `links`, and call `vgi.openLink(name)` if the game wants to show one.
- No web-portal ad scripts or "more games" widgets when `vgi.system.runtime` is set.
- Pause when a controller disconnects. Handle `vgi.on('suspend')`: save within 2 s, stop loops, timers and audio.
- Keep text and important UI inside a 5 % safe area. Text at least 24 px at 1080p.
- Work offline, and contact only the domains listed in `permissions.network`.
- Use `vgi.keyboard()` for text entry and `vgi.save` for saves (per player).
- Bundle all assets and fonts. Load nothing from CDNs at run time.
- No pop-ups, new windows, permission prompts, or more than 3 flashes per second.
- Fill in `rating` and `monetization` truthfully.

## Should
- Show the title screen within 5 s on the class's floor device. Call `vgi.ready()` when it's interactive.
- Cap at 30 fps unless the game needs 60. Turn-based and static screens redraw only on change.
- Mix audio at about −16 LUFS.
- Offer remappable buttons, subtitles, a text size option, and colour-independent cues. Follow `vgi.system.accessibility`.
- Use WebGL2 for `arcade` to `modern3d`. Use WebGPU only for `showcase`, or as an optional `webgpu` feature with a WebGL2 fallback.

## Don't
- Don't target devices below the class floor. Don't require WebGPU outside `showcase`.
- Don't assume one player per console, or a mouse, or a keyboard, or portrait orientation.
- Don't busy-wait or run timers faster than you need.
