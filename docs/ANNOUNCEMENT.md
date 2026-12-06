**English** | [Русский](ANNOUNCEMENT_RU.md)

# HNSRU Client v0.5.0 (x64) — The Modern CS 1.6 Client for HNS, KZ & Surf

**HNSRU Client** is a rebuilt 64-bit Counter-Strike 1.6 client crafted specifically for the **Hide'n'Seek, Kreedz (KZ), and Surf** community.

Everything runs from a single clean `hnsru.exe` (zero legacy UI/browser bloat and no `opengl32.dll` dependency), connects directly to your running Steam client, renders on a native **SDL3 + SDL_GPU** engine (**Direct3D 12** & **Vulkan**) with **MSAA**, **Reversed-Z**, and **CPU occlusion culling**, decouples up to **1000 visual FPS** from authentic **100/133 Hz** physics, and delivers a crisp **Panorama Clean** vector SVG interface in **English, Russian, and Chinese**.

![HNSRU Client Main Menu](assets/01_main_menu.png)

---

## Table of Contents

1. [Silky Visual FPS (up to 1000) with Authentic 100/133 Physics (Split-Loop)](#1-silky-visual-fps-up-to-1000-with-authentic-100133-physics-split-loop)
2. [Ultra-Low Input Lag: Native SDL_GPU Reflex-Lite (`hnsru_reflex`)](#2-ultra-low-input-lag-native-sdl_gpu-reflex-lite-hnsru_reflex)
3. [Direct3D 12 / Vulkan Renderer, MSAA, Post-FX & 4K High-DPI](#3-direct3d-12--vulkan-renderer-msaa-post-fx--4k-high-dpi)
4. [HNS / KZ / Surf Tools: FOG, ShowPre & Jump Stats](#4-hns--kz--surf-tools-fog-showpre--jump-stats)
5. [Panorama Clean UI, Multi-Language (`EN / RU / ZH-CN`) & Interactive HUD Editor](#5-panorama-clean-ui-multi-language-en--ru--zh-cn--interactive-hud-editor)
6. [CS:GO-Style Crosshair & Live Map Radar](#6-csgo-style-crosshair--live-map-radar)
7. [Scoreboard HP, Grouped Friends Playing, Server Browser & Voice Controls](#7-scoreboard-hp-grouped-friends-playing-server-browser--voice-controls)
8. [Native 48 kHz Audio, Category Mixer & Fast Map Downloads](#8-native-48-khz-audio-category-mixer--fast-map-downloads)
9. [Demos (`.dem`), Safe HTML MOTD & Server Compatibility](#9-demos-dem-safe-html-motd--server-compatibility)
10. [Fair Play & Design Choices](#10-fair-play--design-choices)
11. [Quick Player Command Reference](#11-quick-player-command-reference)

---

## 1. Silky Visual FPS (up to 1000) with Authentic 100/133 Physics (Split-Loop)

In classic CS 1.6, your display refresh rate is locked to movement physics: if you raise `fps_max` to get smooth visuals on a 144/240/360/500 Hz monitor, jump gravity breaks, surf ramps start sticking, and servers kick you for high FPS.

**HNSRU Client** separates rendering from movement timing at the engine level:

| Setting | What it means in plain English | Player recommendation |
| :--- | :--- | :--- |
| **`fps_max`** | **Your real physics & movement rate** (how often jumps, strafes, speed, and server updates are calculated). | **`100`** for HNS/KZ/Public, **`133`** for Surf. Servers see your exact physical rate (`100` or `133`). |
| **`fps_override`** | Allows setting physical `fps_max` above 100 (such as 133 for surf). | Enabled automatically when picking the `133 FPS Surf` preset. |
| **`r_fps_max`** | **Visual FPS** sent to your monitor (up to **`1000`**) — does **not** alter jump height, gravity, or movement speed! | **`500`** (default) or match your monitor (`240`, `360`, `500`, `1000`). Set `0` to turn off split-loop. |
| **`r_fps_unfocused`** | **Alt-Tab FPS limit** when the game window is unfocused — cuts idle GPU/CPU usage without breaking Split-Loop physics. | **`60`** (default). Set `0` to disable unfocused limiting. |
| **`r_fps_smooth`** | Camera pacing mode at high `r_fps_max`:<br>• **`0` — Raw CS 1.6**: zero added delay, instant raw 1.6 mouse feel;<br>• **`1` — Interpolated**: butter-smooth camera motion on 240–500 Hz screens;<br>• **`2` — Extrapolated**: responsive predictive smoothing with no sluggish feel. | **`0`** for snappy HNS/KZ strafing, **`1`** for Surf or relaxing spectating. |
| **`cl_spec_interp`** | Zero-extrapolation smoothing for other players and spectator camera movement (in seconds). | **`0.05`** (default) — crisp, jitter-free air movement even at 500+ FPS. |

- **Authentic CS 1.6 Movement & Boost Parity**: restores native GoldSrc `oldz` stair/unduck height smoothing (`150 u/s`), fixes Run Boost camera shaking, and fixes duck hull bounds during HNS Boost player stacking.

![HNS / Physics Settings & Split-Loop](assets/05_options_physics.png)

### Redesigned `net_graph` with Real Physics FPS Readout
Classic `net_graph` often broke on modern drivers or overlapped HUD panels. We rebuilt it (`net_graph 1 / 2 / 3`), integrated it into the **HUD Layout Editor**, and added your **live physics FPS** right next to render FPS:
- White number on the left (`500.0 fps`) — your **visual frame rate**.
- Green **`eng 100.0`** and **`min 99.8`** — your actual **physics engine rate** and recent minimum. When `eng` stays green, physics are rock-solid at `100` Hz with zero jump stutter; if it turns yellow/red, something on your PC is dipping real physics ticks.

---

## 2. Ultra-Low Input Lag: Native SDL_GPU Reflex-Lite (`hnsru_reflex`)

Even with high FPS or VSync on, many players notice a slightly floaty or rubbery mouse feel on modern GPUs. That comes from queued frames piling up ahead of what you actually see on screen, adding invisible lag between hand movement and crosshair motion.

**Reflex-Lite (`hnsru_reflex`)** uses native **`SDL_GPU`** frame-in-flight pacing (`SDL_SetGPUAllowedFramesInFlight` + `SDL_WaitForGPUSwapchain`) to eliminate that queue and line up mouse sampling with each frame:

- **`hnsru_reflex 0` (Off)** — standard classic pacing without queue control.
- **`hnsru_reflex 1` (On — recommended default)** — the sweet spot of smooth frame times and snappy aim:
  1. **Prevents GPU frame buildup**: frames don't stack up behind the scenes waiting to display.
  2. **Just-in-time mouse read**: samples your mouse right before the new frame begins rendering instead of sitting idle after polling early.
  3. **With VSync (`gl_vsync 1`)**: locks smoothly to screen refresh without traditional heavy VSync mouse lag, with safe frame-boundary swapchain updates.
- **`hnsru_reflex 2` (Boost)** — aggressive competitive mode for HNS/KZ and 240+ Hz displays, trimming timing margins down to squeeze out every last bit of mouse responsiveness.

> **How it feels in game:** strafes and flicks feel noticeably tighter, subtle mouse float at 100 physics FPS or under VSync disappears, and `r_fps_max` frame pacing stays steady.

---

## 3. Direct3D 12 / Vulkan Renderer, MSAA, Post-FX & 4K High-DPI

HNSRU Client runs on a modern **SDL3 + SDL_GPU** graphics stack with zero `opengl32.dll` dependency and offline precompiled **HLSL SM 6.0** shaders (DXIL + SPIR-V) — meaning zero runtime shader-compilation stutters:

- **Direct3D 12 & Vulkan GPU Backends**: uses native **Direct3D 12** by default on Windows 10/11, or switch to **Vulkan** directly in **`Options -> Video`** (or via `-vulkan` / `-d3d12`).
- **Live Hardware MSAA (`r_msaa 0 / 2 / 4 / 8`) & Alpha-to-Coverage (`r_msaa_a2c`)**: smooths jagged edges across world geometry, grates, ladders, and masked textures — switches live without restarting.
- **Reversed-Z Depth Buffer (`D32_FLOAT`)**: eliminates far-distance Z-fighting across world geometry, viewmodels, skyboxes, and decals.
- **Composite Post-FX Pass**: pre-UI post-processing with **Bayer 8×8 Dithering** (`gl_dither`), **Color Saturation** (`r_saturation`), and post-gamma (`r_post_gamma`), plus accurate world lightmap `brightness` / `gamma` scaling.
- **High-FPS Renderer Optimizations**:
  - Conservative 128×64 SSE2 **CPU Software Occlusion Culling** (`r_occlusion`) with zero false-occlusion guarantees to skip occluded models and brush entities on complex maps;
  - Static device-local **BSP index buffers**, brush backface culling, load-time **Studio submesh sorting**, static prop caching, and O(1) GPU texture handle management;
  - Full rendering support for external standalone `.bsp` brush models spawned by server plugins (BlockMaker / Surf ramps) and `cl_minmodels` / `cl_min_t` / `cl_min_ct` / VIP model overrides.
- **1440p / 4K High-DPI (Per-Monitor V2) & Multi-Monitor**:
  - Renders UI and fonts in crisp native physical pixels at 125%–200% Windows scaling (no blurry DWM stretching) and discovers full native resolutions across all connected monitors;
  - Switch Fullscreen / Windowed, aspect ratios (`4:3`, `16:10`, `16:9`), and Stretch Aspect **on the fly without restarting or disconnecting**, with clean startup/exit and zero windowed black flash.
- **Custom FOV, Viewmodel & Persistent Texture Filtering**:
  - Customizable **World FOV** (`hnsru_fov`, `10..179`), **Viewmodel FOV** (`viewmodel_fov`, `10..179`), and **Hide Viewmodel** (`hnsru_hide_viewmodel`: Show / Hide All / Hide Knife Only);
  - True **Hor+ widescreen FOV** (`gl_widescreen_yfov`) with classic unzoomed mouse sensitivity parity (sniper `zoom_sensitivity_ratio` applies strictly while scoped);
  - Persistent `gl_texturemode` filtering (Trilinear, Bilinear, Nearest, Nearest No-Mipmaps) that stays saved across restarts and applies cleanly to maps and models.

---

## 4. HNS / KZ / Surf Tools: FOG, ShowPre & Jump Stats

Instead of rough plugin overlays, we built accurate **movement telemetry directly into the client** following standard server rules:

- **Independent Jump Feedback (`hnsru_hud_fog 1`)**: its own customizable HUD element that pops up cleanly right after takeoff:
  - Jump type (**`BHOP`**, **`GS`**, **`SGS`**), exact **`FOG`** (frames on ground), **`IDEAL`** / **`FAIL`** badge, real takeoff speed (`u/s`), and full 31-tick pre+post scroll count (**`CMDS`**);
  - Gently fades out after ~2.2 seconds so your screen stays clear during runs;
  - Works **even with the modern HUD disabled (`hnsru_hud 0`)** — classic sprite fans keep full FOG feedback!
- **Rock-steady Speedometer (`hnsru_hud_speed 1`) & Prestrafe (`hnsru_hud_pre 1`)**: crisp `u/s` readout with dynamic speed colors (white → gold → green → ice blue) and optional Prestrafe display.

![In-Game HUD: FOG 1 IDEAL, Radar, AMXX Menu, net_graph & Telemetry](assets/02_hud_telemetry.png)

- **Jump Stats inside `TAB` (`+showscores`)**: no extra binds needed — open Scoreboard and click **Mouse1 / Mouse2** to switch between **`BHOP`**, **`GS`**, **`SGS`**, toggle **`Last 50` / `ALL`**, or hit **`RESET`** (or use `hnsru_jumpstats_reset`):
  - Full `FOG 1 .. FOG 5` + `IDEAL` breakdown (`CNT`, `IAR`, `LAST`, `%`);
  - **`IDR`** (ideal rate plus early `Fast` vs late `Slow` scroll split);
  - **`AVG PRE`** (average pre-strafe speed) and **`AVG SCROLLS`** per jump.

![Scoreboard (TAB) with HP Column, Steam Avatars & Jump Stats](assets/03_scoreboard_jumpstats.png)

---

## 5. Panorama Clean UI, Multi-Language (`EN / RU / ZH-CN`) & Interactive HUD Editor

Every screen — from Main Menu to Buy Menu, Options, and Scoreboard — follows a unified dark/gold **Panorama Clean** design with crisp **vector SVG icons**, persistent topbar navigation, Dual Kawase backdrop blur, animated menu background, and a live **Client Updates & Changelog** strip right on the home screen.

### Multi-Language Localization (`EN / RU / ZH-CN`)
- All 18 RmlUi screens are fully translated into **English**, **Russian**, and **Simplified Chinese**.
- **Automatic OS language detection** on first launch (`hnsru_lang "auto"`), plus **instant live language switching without restarting** from **`Options -> Player`** or the compact **`EN / RU / 中文`** button in the topbar.
- **Zero-hardcode JSON dictionaries**: override or contribute translations via external `<exe_dir>/hnsru_lang/*.json` or `<gamedir>/hnsru_lang/*.json` files, backed by Unicode CLDR pluralization and **bilingual UTF-8 Options search** (search simultaneously by English, Russian, or Chinese labels and CVar names).

### Drag-and-Drop HUD Editor (`hnsru_hud_edit` or Pause Menu)
**Drag any HUD element with your mouse, resize X and Y independently from corners or edges, nudge with Arrow keys** (`Shift` for ratio lock / bigger steps), toggle **Grid & Snap** (grid, screen center, edges), and **scale cleanly from `0.50x` to `4.00x`**:
- **All customizable widgets**: Health & Armor (supports HP > 255, `∞` godmode readout, and spectated target HP), Weapon & Ammo, Round Timer, Speedometer, separate **FOG Notification**, Chat Feed, Minimap Radar, Voice Speakers, Killfeed, FPS Counter, Spectator Banner, Scoreboard, and **NetGraph**.
- **Per-element Frame Styles & Visibility**: switch any widget between **`Rounded`** (default), **`Box`**, and **`No-Box`**, or toggle visibility with the eye icon.
- **Shareable HUD Codes (`HNSRU-HUD-...`)**: copy and import complete HUD layouts in one click; layouts save automatically to `cstrike/hnsru_hud_layout.cfg`.

![Interactive HUD Layout Editor](assets/04_hud_editor.png)

### More UI Upgrades
- **Classic HUD Toggle (`hnsru_hud 0`)**: brings back classic green/amber 1.6 sprites anytime while keeping crisp UTF-8 chat, AMXX menus, server HUD/DHUD text, and FOG notifications.
- **Unicode Chat, CJK Fallback & Text Selection**: full UTF-8 support (Cyrillic, CJK, and Windows system symbol fallback fonts), character-level text selection (`Ctrl+C` / `Ctrl+V` / `Ctrl+A`), and right-click `Copy` / `Cut` / `Paste` context menus across Console, Chat, and UI inputs.
- **Clean AMXX Menus & Server Text**: checkpoint menus, KZ timers, and map records render cleanly without flicker, preserving right-aligned columns (`\R`) and colors (`\r`, `\y`, `\w`, `\d`).
- **Developer Console**: translucent console with command history, live autocomplete suggestions, character selection, and one-click copy to clipboard.

![Developer Console with Autocomplete](assets/08_console.png)

- **Buy Menu & Team Select**: all familiar CS 1.6 hotkeys (`1–8`, `0` back, `A / F1` Auto-Buy, `R / F2` Re-Buy) with weapon stat previews and budget highlights.

![Buy Menu](assets/09_buy_menu.png)

- **Live Options Search & Key Bindings (`Options -> Key Bindings`)**: filter any setting or CVar across all tabs instantly, bind up to 2 keys per action (keyboard, mouse, and **scroll wheel** for jump/duck), plus custom command binds (`say /cp`, `+hook`, etc.).

---

## 6. CS:GO-Style Crosshair & Live Map Radar

### CS:GO Crosshair (`hnsru_crosshair 1`)
Customize your crosshair in **`Options -> Crosshair & Radar`** just like CS:GO:
- Styles `0..5` (static `style 4`, dynamic `style 2/3`, 1.6 recoil `style 5`);
- Length, thickness, gap (including negative values), center dot, T-style, black outline, alpha, and full RGB color;
- Live preview across **Dark / Dust / Sky / Bright** backgrounds plus ready-made presets;
- **Share Code Import & Export (`CSGO-xxxxx-xxxxx-xxxxx-xxxxx-xxxxx`)** — paste any crosshair code directly from CS:GO/CS2.

![CS:GO Crosshair Customization & Share Code](assets/06_options_crosshair.png)

### Automatic BSP Radar (`hnsru_radar 1`)
Most HNS, KZ, and Surf maps don't ship `overviews/*.bmp` files, leaving the classic radar blank. Our built-in overhead mapper generates a clean live radar from the map itself:
- Works **automatically on any map**;
- Smart height slicing (`hnsru_radar_zcut`) so multi-level HNS maps clearly show your floor and nearby routes;
- Two styles (`hnsru_radar_style`: `0` textured / `1` tactical blueprint);
- FOV cone, teammate/spectator markers, **`▲` / `▼`** elevation indicators, speaking highlight, and bomb icon;
- **Square Overview on `TAB`** (`cl_radar_square_with_scoreboard 1`) plus familiar scaling/rotation CVars (`cl_hud_radar_scale`, `cl_radar_scale`, `cl_radar_rotate`, `cl_radar_always_centered`).

---

## 7. Scoreboard HP, Grouped Friends Playing, Server Browser & Voice Controls

- **Redesigned Scoreboard (`TAB`)**:
  - Dedicated **`HP` / `DEAD`** column (`PLAYER | VOICE | HP | K | D | MS`) with color-coded status pills (`≥ 60` green, `30–59` amber, `< 30` red, muted `DEAD`, `-` when hidden by server);
  - Team scores (`T` / `CT`) placed cleanly above each team column, brighter team-colored names, compact inline Spectators chips, Steam avatars (`scoreboard_showavatars 1`), and zero-overlap Jump Stats.
- **Instant Voice Control in `TAB`**: click **Mouse1 / Mouse2** in Scoreboard to reveal the cursor, press **`M` (Mute)** or set **per-player volume (`0%..200%`)** — saved automatically by SteamID64! Right-click opens their Steam profile in Steam Overlay.
- **Grouped Friends Playing (Main Menu & ESC Pause Menu)**:
  - Groups online Steam friends by server (`N friends · M servers`, server name, player count, ping, avatar chips, map name, live **`Info`** modal, and one-click **`Join`**) — available right on the Main Menu and docked inside the in-game **ESC Pause Menu**.
- **Built-in Steam Server Browser**:
  - **`Favorites`** (with one-click Star toggle), **`History`**, **`LAN`**, **`Friends`**, and **`Direct`** (`ip:port` connect with password & Reconnect);
  - Live ping, column sorting, vector **`VAC`**, **`PW`**, and favorite star icons, collapsible filters, **`Game Info`** player/time modal, and right-click context menu.

![Steam Server Browser](assets/07_server_browser.png)

---

## 8. Native 48 kHz Audio, Category Mixer & Fast Map Downloads

- **Native 48 kHz WASAPI Linear Audio Resampler & HQ Voice (`voice_hq 1`)**: eliminates USB DAC crackling and delivers crisp, distortion-free 48 kHz game audio and voice comms with clipping protection.
- **Per-Category Volume Mixer (`Options -> Audio`)**:
  - `hnsru_vol_steps` — **footsteps** (keep crisp at 100%);
  - `hnsru_vol_weapons` — gunshots & knife swings;
  - `hnsru_vol_ambient` — map ambient noise (dial it way down if you like);
  - `hnsru_vol_shells` — shell casings;
  - `hnsru_vol_vox` — radio & announcements;
  - `hnsru_vol_world` — doors, buttons, and map triggers.
- **Multi-threaded FastDL (`hnsru_fastdl 1`)**: fast parallel downloads of maps, models, and sounds from HTTP/HTTPS servers (configurable via `hnsru_fastdl_threads`).

---

## 9. Demos (`.dem`), Safe HTML MOTD & Server Compatibility

- **32-bit CS 1.6 & HL25 Demo Playback**: play old `.dem` recordings seamlessly on x64 using the Demo Browser and compact **`F2`** playback bar (pause, seek, `0.25x .. 4x` speed, frame step) with smooth 500+ FPS playback interpolation.
- **Safe HTML MOTD**:
  - Server rules, rank pages, and stats open cleanly with optional auto-mute (`hnsru_motd_mute 1`) or plain-text mode (`cl_disablehtmlmotd 1`);
  - Locked down to standard web pages (`http://` / `https://`) without risky local links or redirects.
- **Improved Classic Server Compatibility**:
  - Fixes false `Fake client. Connection was in idle state.` kicks on classic servers;
  - Serializes `custom.hpk` in authentic 32-bit GoldSrc layout for full `hl.exe` and server spray compatibility;
  - Preserves smooth compatibility with standard server file and setting checks.

---

## 10. Fair Play & Design Choices

We made several intentional decisions to protect community integrity:

### Why is Single-Player / Local Listen Server disabled?
This is a deliberate Fair Play choice for **KZ/HNS/Surf World Records (WR)**:
- HNSRU Client provides built-in training visuals right on screen (**FOG** indicator, **CMDS** scroll counter, speedometer, crosshair, and **Split-Loop FPS**).
- Many external KZ communities **do not accept `.dem` records recorded on modified clients**.
- Removing the local single-player server option prevents players from **accidentally or intentionally recording an unaccepted WR demo** here and losing a valid time.
- **HNSRU Client is built as an online server client** (while keeping the **`LAN`** tab active if you run a separate dedicated server on your local network).

### Other Core Decisions
- **Genuine Steam Only**: connects directly to your running Steam client for real accounts, avatars, friends, and voice chat.
- **Single `hnsru.exe` Executable**: zero messy DLL mismatches in your game folder.
- **Ed25519-Signed Auto-Updater & Safe Config Persistence**:
  - Updates from **`release`** by default, or add **`-beta`** to launch options for preview builds;
  - Never restarts mid-match — shows a clean **`CLIENT OUTDATED`** top pill in-game instead;
  - Atomically flushes all configs (`config.cfg`, `hnsru_user.cfg`), HUD layouts, window layouts, and favorites before restarting into an update;
  - Check the latest patch notes anytime via the home screen or `hnsru_changelog` in console.

---

## 11. Quick Player Command Reference

| Command / CVar | Default | Range / Values | Description |
| :--- | :--- | :--- | :--- |
| `fps_max` | `100` | `20..100` (`..1000` with `fps_override 1`) | Real physics & movement rate (`100` HNS/KZ, `133` Surf) |
| `r_fps_max` | `500` | `0` or `20..1000` | Visual display FPS (`0` or `<= fps_max` disables Split-Loop) |
| `r_fps_unfocused` | `60` | `0` or `10..1000` | Alt-Tab / unfocused FPS cap (`0` to disable) |
| `r_fps_smooth` | `0` | `0` / `1` / `2` | Local camera pacing (`0` Raw 1.6 / `1` Lerp / `2` Extrap) |
| `cl_spec_interp` | `0.05` | `0.0..0.25` | Spectator-only interpolation delay in seconds (`0` Off = uses `ex_interp`; when `> 0`, uses `max(ex_interp, cl_spec_interp)` while spectating without affecting live play) |
| `cl_bobstyle` | `0` | `0` / `1` / `2` | Viewmodel bobbing (`0` Classic CS 1.6 / `1` HL25 tilt / `2` Off) |
| `hnsru_reflex` | `1` | `0` / `1` / `2` | Native `SDL_GPU` Reflex-Lite low-latency pacing (`0` Off / `1` On / `2` Boost) |
| `hnsru_reflex_max_queued` | `1` | `1..3` | Maximum in-flight GPU frames when `hnsru_reflex` is active |
| `r_msaa` | `0` | `0` / `2` / `4` / `8` | Live hardware MSAA anti-aliasing |
| `r_msaa_a2c` | `1` | `0` / `1` | MSAA Alpha-to-Coverage for grates, ladders & masked textures |
| `r_occlusion` | `1` | `0` / `1` | Conservative SSE2 CPU software occlusion culling |
| `r_saturation` | `1.0` | `0.0..2.0` | Post-FX color saturation multiplier (`0.0` grayscale, `> 1.0` vivid) |
| `r_post_gamma` | `1.0` | `0.5..2.0` | Post-FX display gamma (`< 1.0` brightens dark maps without nightvision) |
| `gl_dither` | `1` | `0` / `1` | Pre-UI Bayer 8×8 dithering pass |
| `hnsru_fov` | `90` | `10..179` | Custom world Field of View |
| `viewmodel_fov` | `90` | `10..179` | Custom viewmodel Field of View |
| `hnsru_hide_viewmodel` | `0` | `0` / `1` / `2` | Viewmodel visibility (`0` Show / `1` Hide All / `2` Hide Knife Only) |
| `hnsru_startup_screen` | `home` | `home` / `servers` / `history` / `demos` (`0..3`) | Initial screen opened on client launch |
| `hnsru_lang` | `auto` | `auto` / `en` / `ru` / `zh_cn` | Interface language |
| `net_graph` | `0` | `0..3` | Network graph & physics/render FPS monitor |
| `hnsru_hud` | `1` | `0` / `1` | Panorama Clean HUD (`1`) or classic 1.6 sprites (`0`) |
| `hnsru_hud_edit` | *(command)* | — | Open interactive drag, X/Y resize, grid/snap & share-code HUD editor |
| `hnsru_hud_fog` | `1` | `0` / `1` | Show FOG / ShowPre jump readout (works even with `hnsru_hud 0`) |
| `hnsru_hud_speed` | `1` | `0` / `1` | Speedometer below crosshair |
| `hnsru_hud_pre` | `1` | `0` / `1` | Show Prestrafe readout below speedometer |
| `hnsru_jumpstats_reset` | *(command)* | — | Reset BHOP / GS / SGS Jump Stats in `TAB` |
| `hnsru_crosshair` | `1` | `0` / `1` | CS:GO-style crosshair + Share Code import/export |
| `hnsru_radar` | `1` | `0` / `1` | Automatic live radar from map geometry |
| `hnsru_radar_style` | `0` | `0` / `1` | Radar look (`0` textured / `1` blueprint) |
| `hnsru_vol_steps` | `1.0` | `0.0..1.0` | Per-category volume (`hnsru_vol_ambient`, `hnsru_vol_weapons`, `hnsru_vol_shells`, `hnsru_vol_vox`, `hnsru_vol_world`) |
| `hnsru_fastdl` | `1` | `0` / `1` | Multi-threaded HTTP/HTTPS FastDL downloads |
| `hnsru_fastdl_threads` | `8` | `1..15` | Parallel worker threads for FastDL |
| `hnsru_motd_mute` | `1` | `0` / `1` | Mute audio in HTML MOTD (`cl_disablehtmlmotd 1` for text only) |
| `hnsru_changelog` | *(command)* | — | Open the latest update changelog window |
