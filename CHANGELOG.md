**English** | [Русский](CHANGELOG_RU.md)

# Changelog

## [0.8.1] — 2026-12-15

### Vulkan Alt-Tab / Minimized Crash Hotfix
- **Fixed Vulkan crash (`0xC0000005` at `+0x60D489` in `VULKAN_INTERNAL_CreateUniformBuffer`) while minimized (`Alt+Tab`) or loading large maps**: in SDL3's Vulkan backend, `SDL_SubmitGPUCommandBuffer` skips completed command-buffer cleanup and uniform-buffer pool recycling whenever a window is claimed but no swapchain image was acquired (`swapchain_tex_ == nullptr` while minimized), eventually exhausting `VkDeviceMemory` allocations. `GpuDevice::EndFrame()` now drains unpresented minimized frames synchronously via `SDL_WaitForGPUFences`, and `GpuDevice::FlushOffFrameUploads()` periodically fence-drains batched off-frame texture uploads during heavy map loads.

---

## [0.8.0] — 2026-12-15

### HNS & KZ Training Lab 2.0 & Grenade Lineup Lab (PiP)
- **Redesigned Training Lab UI & instant map browser (`ESC -> Training`)**: streamlined 4-mode layout (**Practice**, **KZ Run**, **Boost Bots**, **Scroll `1010101`**) with virtualized zero-lag installed map search (`All` / `KZ / Bhop` / `HNS`) and 1-click launch of any technique (`LongJump`, `Bhop`, `GS`, `SGS`, `Strafe Sync`, `Grenade Lab`) on procedural 100 FPS arenas (`LJ Arena`, customizable `Bhop Arena` block size & gap distance, `GS/SGS Track`, `0G Skybox` with floor) or any installed `.bsp` map (`10aa` / `100aa`).
- **Grenade Lineup Trainer (`Smoke` / `Flash`) with live Landing PiP camera**: exact ReGameDLL gravity/bounce/skybox trajectory preview ribbon plus a live Picture-in-Picture landing inset when lineups travel behind walls (`/smoke`, `/flash`, `/rethrow`, `/tpthrow`, `/clear`).
- **Movement Coach & single-jump strafe diagnostics**: configurable sample size down to **1 (Every Jump)** for immediate post-jump unit-loss analysis, detailed `Strafe #1` & per-strafe breakdown, hand angular-speed & sensitivity recommendations, jump boundary dividers & strafe numbering on **Paused Strafe Arches**, independent global toggles, and full **HUD Editor** placement/scaling for **Strafe Arches** and **Scroll HUD**.
- **Scroll Pattern Trainer (`1010101`)**: dual engine-frame & millisecond (`ms`) timing analysis, top-pinned summary metrics, merged/gap pattern rendering (`vv-vv` on `11011`, `101110`, `0100001`), and filtered real-time waveform display.
- **Multi-Bot Boost Recorder & Practice QoL**: previous recorded bots run simultaneously while recording additional bots; trigger-based playback & recording activation (`RUN`, `+USE` pick, `2x +USE` 2-pick with audible start cue, `JUMP`, `DUCK`); bots hold final pose at end of playback and snap to start on `/gc`; per-bot collision toggle & bot removal; `+hook` enabled across all practice modes (except `0G Skybox`); direct console/key binds without `say` (`bind <key> /cp`, `/gc`, `/tp`, `/gocheck`, `/stuck`, `/setstart`) and preserved manual `/setstart` across start-button presses.
- **KZ-Rush-style LJStats & calibrated metronomes**: classic side/lower LJStats HUD layout, authentic KZ-Rush `/showpre` speed tier colors, `/ljs` toggle across all modes, and demo-verified `SBJ` & `DDRUN` metronome cadence.

### Renderer Performance (2x–3x BSP Boost) & Direct3D 12 Stability
- **CS:GO-style BSP VisCluster & normal-cone culling**: bakes BSP leaf intersections into visibility clusters with normal-cone backface range culling, static Early-Z index buffers, T-junction-free face triangulation, inverted active-decal queues, and 0-entity software-occlusion skip (`2x–3x` higher FPS and `~0.05 ms` CPU world draw on dense open maps).
- **Fixed deterministic Direct3D 12 crash (`0xC0000005` at `+0x3E7CA1`) with Steam Overlay, OBS Studio, GamePP & `Alt+Tab` (#6, #7, #8)**: replaced destructive live `IDXGISwapChain` recreation (`0x80070005 E_ACCESSDENIED` when DXGI overlays hold a COM reference) with in-place present-mode updates and fence-paced 1-frame-in-flight Reflex sync, skipped swapchain acquire/present while minimized, added explicit Win32 fullscreen `SW_RESTORE` handling under OBS Window Capture, and disabled legacy HL25 OpenGL GLSL stub loading (`gl_shaders/vs_world.vert`).
- **Fixed Spectator `+use` PiP MSAA corruption, `cycler_sprite` `.mdl` rendering (e.g. `de_piranesi` trees), and `func_illusionary` brush submodel origins (e.g. `1c1c-compile`)**.

### Local Server Physics (modern-hlds) & KZ Demo Compatibility
- **1:1 Vanilla / ReGameDLL `func_door` & `func_button` behavior**: accurate player-door collision & cyclic edge-riding (`cs_assault`), return/toggle states, button trigger audio, and timer start crash fix.
- **Full LAN `.dem` compatibility with KZ demo parsers (`publicdemoview.com`, etc.)**: authentic netchannel/demo headers, recorded player `SteamID` userinfo, and start/stop `func_button` sound events for automatic run-time parsing.

### Networking, Player Models & Radar
- **Fixed high-FPS player model animation shaking & tearing**: root-cause fix for studio entity sequence/gait/blend interpolation across Split-Loop visual frames.
- **Smooth rendering during server `choke`, reliable teammate radar tracking, and server `changelevel` crash fix**.

### Client Verification (HNSRU Attestation) & Localization
- **Cryptographic Client Attestation & `hcl_snap` support**: non-blocking Ed25519 verification handshake for the `hnsru_amxx` server module (`hcl_list`, `hcl_info`, `hcl_snap`) while preserving full FunGun EasyCheatDetector compatibility.
- **Full RU / EN / 简体中文 (`ZH-CN`) localization** across all Training Lab UI, HUD widgets, and Movement Coach tips.

---

## [0.7.4] — 2026-12-07

### HTML MOTD Enlarged Window Fix & `hnsru_reflex 1` Visual FPS Stability
- **Fixed complete mouse & keyboard freeze when enlarging animated HTML MOTD windows (e.g. `KZ-TOP` ranking SPAs at `1080p` / `2K` / `4K`)**: offloaded WebView2 `Page.screencastFrame` JSON/Base64 extraction, `stbi_load_from_memory` JPEG decoding, and RGBA premultiplication off the Win32 STA UI thread onto a dedicated background worker thread with post-decode `screencastFrameAck` backpressure (`<= 40 FPS`), deferred live WebView2 resize RPCs until drag-resize completion, clamped offscreen capture viewports to `1920x1080` with matching high-DPI pointer coordinate scaling, and updated GPU MOTD textures in place via cycled `SDL_GPUTransferBuffer` uploads instead of recreating textures every frame.
- **Fixed unstable visual FPS (`257–284` instead of `300.0`, `6.7 ms` frame drops) when `hnsru_reflex 1` is enabled in Split-Loop**: moved the low-latency swapchain-slot wait out of `OnPostSwap` into `HnsruReflex_WaitBeforeInput` (after the FPS-cap timer sleep, right before mouse/keyboard input polling, with `100 Hz` `cmd_tick` deadline protection) so GPU frame execution overlaps with CPU sleep instead of stalling `SCR_UpdateScreen()`, inflating Split-Loop peak draw-cost estimates, or triggering false GPU-bound `FramePacer` sleeps.
- **Eliminated cumulative sleep-jitter phase drift in Split-Loop (`144` / `180` / `200` / `240` / `300` / `360` / `500` FPS)**: anchored `FramePacer::OnFrameAccepted` directly to `realtime` sync timestamps across `cmd_tick` execution, merged pre-`cmd_tick` wakeup clamping into a single `WaitForCmdTick` sleep, and preserved fractional render-grid cadence on non-integer `2x+` monitor rates (`240` / `360` Hz) while keeping instant harmonic phase lock on integer multiples (`200` / `300` / `400` / `500` FPS).

---

## [0.7.3] — 2026-12-06

### Legacy WDDM 1.x Fullscreen, D3D11 Alt-Tab / Toast Fix & Split-Loop 200+ FPS Stability
- **Fixed Windows 10 `IDXGIFactory5` false-positive `ALLOW_TEARING` on legacy WDDM 1.x D3D11 GPUs (`Radeon HD 5000/6000`, Catalyst `8.17.x`)**: `IDXGIFactory5::CheckFeatureSupport(DXGI_FEATURE_PRESENT_ALLOW_TEARING)` reports OS-level DWM capability (`TRUE`) on Windows 10 even when the active GPU driver is WDDM 1.x (`UMD < 21`, `FL 11_0`), which previously selected `FLIP_DISCARD` and locked Fullscreen to 75 Hz VBlank. The D3D11 backend now verifies the active adapter's WDDM 2.1+ driver version (`UMD >= 21` and `FL >= 11_1`) before enabling Flip-Model tearing, routing WDDM 1.x GPUs cleanly to uncapped `DXGI_SWAP_EFFECT_DISCARD`.
- **Fixed Direct3D 11 Fullscreen `Alt+Tab` and desktop toast notifications dropping out of Independent Flip (`100 FPS` lock + DWM input lag)**: stopped passing `IDXGIDevice1::SetMaximumFrameLatency(1)` on `FLIP_DISCARD` swapchains (which stalled `Present(0, ALLOW_TEARING)` on DWM's desktop VBlank token during Composed Flip transitions and prevented Independent Flip re-promotion), matched SDL3 D3D12's GPU `D3D11_QUERY_EVENT` frame-slot pacing + `DXGI_SCALING_NONE` / 2-buffer Flip setup, and explicitly raised + recreated the D3D11 swapchain on Fullscreen restore.
- **Fixed periodic 5-second FPS dips (`160–175`) at `r_fps_max 200+` introduced in `v0.7.2`**: scoped fractional render-grid phase preservation (`AdvanceSplitRenderGrid`) strictly to sub-2x incommensurate caps (`120` / `144` / `165` / `180` FPS vs `100 Hz` physics), restoring instant 1-frame harmonic re-sync (`oldrealtime = realtime`) for `200` / `240` / `300` / `500` FPS.
- **Accurate 0.5s sliding-window visual FPS counter (`cl_showfps` & `net_graph`)**: replaced Half-Life's legacy 2-frame `0.4/0.6` (`0.5/0.5`) instantaneous EMA with a 0.5s wall-clock sliding ring buffer (`frames / sum_dt`, matching `eng` FPS), eliminating `100..122` readout aliasing at `r_fps_max 120` and single-frame latch spikes on the HUD.

---

## [0.7.2] — 2026-12-06

### Legacy GPU Fullscreen, Frame Pacing, Classic Bob & Pinned Servers
- **Legacy WDDM 1.x Direct3D 11 `DXGI_SWAP_EFFECT_DISCARD` fallback**: added non-blocking `IMMEDIATE` `Present(0, 0)` BitBlt discard swapchain path when Flip-Model tearing is unavailable.
- **Fixed `r_fps_max 120` / `144` phase-reset lock and `hnsru_reflex 1` `eng` FPS dips on older GPUs (`Radeon R7 250`)**: preserved fractional visual render cadence across deferred `cmd_tick` frames, excluded open console/menu UI frames from gameplay peak draw-cost tracking, woke `HnsruReflex_WaitForCmdTick` 200 µs ahead of `100 Hz` ticks, and eliminated 2-frame `ema_fence_wait` oscillation when GPU-bound.
- **1:1 vanilla remote player interpolation & 100 Hz clock slewing in Split-Loop**: bypassed redundant 10 ms exponential `VisualDamping` on live remote players and gated `CL_AdjustClock()` strictly to `100 Hz` `cmd_tick`s.
- **Classic CS 1.6 viewmodel bobbing (`cl_bobstyle`)**: `0` = Classic CS 1.6 default without HL25 side-tilt, `1` = HL25 tilt, `2` = Off / Static (**Options → HNS / Physics**).
- **Startup Window selector (`hnsru_startup_screen`) & Pinned Servers**: choose whether launching opens **Home**, **Servers (Favorites)**, **Servers (History)**, or **Demos**, and pin/reorder favorite or history servers.

---

## [0.7.1] — 2026-12-06

### HTML MOTD & CJK / IME Input Stability
- **Fixed client freeze when clicking inside HTML MOTD pages under East-Asian / third-party IMEs**: migrated MOTD WebView2 hosting to windowless DirectComposition (`CreateCoreWebView2CompositionController`) on a disabled offscreen host window, eliminating cross-process `AttachThreadInput` focus contention.
- **Scoped `SDL_StartTextInput` & IME activation strictly to focused text inputs**: IME composition now activates only when an editable `<input>` / `<textarea>` is focused in UI menus or inside an HTML MOTD page.

---

## [0.7.0] — 2026-12-06

### Engine FPS Stability, Dedicated HUD Context & Micro-Freeze Fixes
- **Locked-in 100 Hz physics (`eng` FPS) on slides & full 32/32 servers**: rolling-peak render deadline envelope in `ShouldDeferRenderForCmdTick`, sub-millisecond `cmd_tick` sleep guarding, and throttled idle Win32 message-pump polling.
- **Dedicated in-game HUD RmlUi context & ~10× faster HUD layout**: isolated `hud.rml`, `chat.rml`, and `amxx_menu.rml` into a lightweight in-game context (`0` heavy menu/scoreboard updates during active gameplay).
- **Eliminated micro-freezes on chat, `TAB`, and `ESC` & smooth spectator speedometer**: persistent DOM pooling for chat rows, background thread for atomic config disk flushes, 150 ms OLS regression spectator speed filter, and fixed silent client weapons after server switches.

---

## [0.6.7 – 0.6.11] — 2026-12-03 .. 2026-12-05

- **HUD & Config (`0.6.11`)**: independent Health / Armor / Money HUD elements & `Target ID` (`hud_centerid`) in HUD Editor, digits-only FPS pill, crash-safe `FlushFileBuffers` atomic config writes with `.bak` auto-recovery, and smooth HTML MOTD body wheel scrolling.
- **Chat & CI (`0.6.10`)**: fixed chat input vertical jump when typing and migrated to automated clean-room GitHub Actions builds with Ed25519 signing.
- **Stability, Audio & Scoreboard (`0.6.9`)**: fixed `CL_ParsePacketEntities` heap overflow (#5) and GPU device-lost NULL deref (#5), made `stopsound` stop MP3/CD streams, expanded Windows Unicode fallback fonts, added `hnsru_hud_outline`, and ~43% faster adaptive `TAB` scoreboard with scale slider (`0.60..1.60`).
- **Renderer & MP3 (`0.6.7–0.6.8`)**: fixed black textures on unlit/no-RAD maps, 5:4 (`1280×1024`) Steam FOV parity, `gl_dither 0` skybox brightness, >80-bone Vulkan studio models, crisp `STUDIO_NF_NOMIPS` skins, and native x64 MP3 playback.

---

## [0.6.6] — 2026-12-03

### Sound Engine Crash Fix & Updater Relaunch Hygiene
- **Fixed crash when connecting to servers with missing or evicted sounds (`S_MixChannelsToPaintbuffer`)**: added missing null-cache handling in the audio mixer (`S_MixChannelsToPaintbuffer`, `S_CheckWavEnd`, `S_LoadSound`, `S_LoadStreamSound`, and `VOX_LoadSound`), guarded stream channel cleanup against freeing unallocated cache entries, protected against invalid loop ranges on malformed `.wav` files, and prevented `S_FindName` from recycling `sfx_t` slots still playing on active or ambient channels during map transitions.
- **Clean updater relaunch environment**: `Restart & Apply` now strips stale inherited Steam session environment variables (`SteamUser`, `SteamAppUser`, `SteamClientLaunch`, `SteamOverlayGameId`, `SteamTenfoot`, `SteamID`, `STEAM_ID`) when spawning the updated client executable.

---

## [0.6.5] — 2026-12-03

### Renderer Performance (Direct3D 12 / Vulkan / Direct3D 11)
- **Fixed severe FPS drops on servers with animated / remapped custom models** (such as color-cycling `Remap*` / `DM_Base.bmp` studio skins): replaced per-entity texture destroy/recreate churn with a content-addressed 512-slot LRU remap skin cache keyed by model, texture, and effective colors. Entities now share cached GPU textures with zero mid-frame texture recreations or render-pass splits (restoring up to ~10× higher FPS on Direct3D 12 in remap-heavy scenes).
- **Fixed Direct3D 12 unaligned texture upload stalls**: aligned RGBA8 texture uploads and small mipmap levels (`32..1`) in the ring transfer buffer to D3D12's 256-byte row-pitch requirement (`64` pixels), eliminating temporary per-upload staging buffer allocations and slow row-repack fallbacks on non-64-aligned textures (such as `200x280` skins).
- **Faster map & custom model loading**: batched off-frame GPU texture and buffer uploads during map/model precaching into compact command-buffer submissions instead of submitting one GPU command buffer per texture, noticeably speeding up initial map load on Direct3D 12, Vulkan, and Direct3D 11.

---

## [0.6.4] — 2026-12-03

### ReChecker File Consistency Hotfix (Steam `hw.dll` Parity)
- **Fixed false `Bad file` kicks on ReChecker servers introduced in `v0.6.3`** (such as `Bad file cl_dlls/particleman.dll` and `Bad file models/player/leet/leet.mdl`): restored exact Steam `hw.dll` `CL_SendConsistencyInfo` / `MD5_Hash_File` behavior by keeping the MD5 `digest` buffer scoped across all iterations of the consistency loop without zeroing it on missing files. ReChecker prepends `delta.lst` and detects missing files specifically by comparing `hash == m_PrevHash`; zeroing the digest in `v0.6.3` reset ReChecker's `m_PrevHash` to `0` and caused ReHLDS to reject the very next existing file. Zero-initializing `digest` once before the loop (instead of per-iteration) eliminates both the `v0.6.2` inner-scope UB and the `v0.6.3` `m_PrevHash == 0` regression while keeping the `cl.consistency_list[].filename` use-after-free fix intact.

---

## [0.6.3] — 2026-12-03

### Server Compatibility, File Consistency & Crash Diagnostics
- **Fixed false file-consistency kicks (`Bad file ...`) on ReChecker / `force_unmodified` servers**: zero-initialized `MD5_Hash_File` digests when a checked file does not exist (preventing uninitialized stack or previous-file hashes from being reported for non-existent cheat probes such as `CT-Shield.asi`), eliminated a use-after-free in `cl.consistency_list[].filename` when unsafe file types (`.asi`, `.dll`, `..`) are skipped from downloads, and enabled `FS_FileExists` checks unconditionally for `force_model_specifybounds_if_avail`.
- **FastDL compatibility**: added `.detail`, `.lmp`, `.ogg`, and `.loc` to allowed FastDL asset extensions and allowed download roots located inside user symlinked/junctioned Steam library folders (while still blocking reparse points inside server-provided relative paths).
- **Automatic crash dumps**: fatal crashes and unhandled exceptions now save a minidump (`.dmp`) and human-readable diagnostic summary (`crash_report.txt` with version, GPU backend, map, server, and FastDL context) to `<exe_dir>/crashdumps/` to speed up bug triage.

### 5:4 (`1280x1024`) FOV Parity & Crisp FBO Upscaling
- **Steam-exact 5:4 FOV parity**: resolutions narrower than 4:3 (such as `1280x1024`) now always lock to the classic 4:3 vertical FOV baseline (`86.30°` HFOV / `73.74°` VFOV) regardless of `gl_widescreen_yfov`, matching Steam CS 1.6 pixel-for-pixel.
- **Sharp 5-tap Catmull-Rom FBO upscaling (`r_upscale_filter`)**: non-native resolutions scaled inside the FBO composite pass (e.g. `1280x1024 -> 1080p`) now use a crisp 5-tap Catmull-Rom bicubic filter by default (`r_upscale_filter 1`; `0` = bilinear, `2` = nearest) with zero overhead at 1:1 native resolution and without `-nofbo` Alt-Tab issues.

### Developer Console Performance & Input Fixes
- **Eliminated console open and typing freezes**: replaced full 500-line DOM teardown/rebuild on open/close with an incremental warm DOM log, switched autocomplete scoring to zero-allocation ASCII matching with top-5 `partial_sort`, and reduced idle console polling from 30 Hz to 4 Hz.
- **Vanilla Tab completion**: pressing `Tab` in the Developer Console now appends a trailing space after completing a command or CVar while still cycling through matches on repeated `Tab` presses.
- **Fixed `Ё` / `` ` `` in chat and text fields**: pressing the physical grave/tilde key while typing in game chat (`say` / `say_team`) or any non-console text field (such as Options Nickname or Search) now types the character instead of opening the console.

### HUD, Radar, Scoreboard, Chat & Options Fixes
- **Fixed chat texture corruption**: deferred RmlUi font/glyph atlas updates before rendering so incoming Cyrillic/UTF-8 chat messages can no longer turn into white texture blocks.
- **Fixed radar ghost players & leaked enemy HP**: stale radar dots now clear cleanly on disconnect, death, team change, or out-of-range updates, and enemy health is never exposed on the radar or scoreboard.
- **Radar Icon Scale** (`hnsru_radar_icon_scale`, `0.50..2.00`, default `1.00`): added a slider in **Options -> Crosshair & Radar** (EN / RU / ZH-CN) to scale radar arrows and player dots independently.
- **Grenade ammo display**: holding HE / Flashbang / Smoke now shows a clean single grenade count without `/ 0` or the `AMMO` label.
- **Scoreboard Steam Blocked badge**: players blocked in Steam now show a dedicated blocked icon in the Tab scoreboard.
- **Complete `hud_draw 0` coverage**: `hud_draw 0` now hides all HUD layers consistently, including spectator banners, centerprint, progress bars, statusbar, chat log, AMXX menus, and AMXX HUD messages.
- **Fixed Options Nickname spam**: editing Nickname in **Options -> Player** now commits `name` once on Enter, Apply, blur, or closing Options (rejecting blank names) instead of spamming the server on every keystroke.

---

## [0.6.2] — 2026-12-02

### Direct3D 12 Renderer Fix
- **Fixed D3D12 beam/sprite corruption after decals**: separated 32-byte dynamic decal vertices (`gl3_brushvert_t`) and 24-byte immediate-mode vertices (`ImmediateVertex`, used by beams, particles, and sprites) into dedicated GPU vertex buffers and added vertex-stride tracking in the command executor. Previously, when a world decal (such as a player spray) rendered right before `TE_BEAMPOINTS` jump-trajectory beams on Direct3D 12, SDL3's D3D12 backend retained the 32-byte decal stride across the pipeline switch, stretching beam quads into full-screen horizontal green/yellow/white bands at certain camera angles.
- **Beam & fog hardening**: guarded `hudWorldToScreen` against near-zero `clip_w` when a beam endpoint crosses the camera plane (preventing `Inf`/`NaN` screen normals) and replaced the debug-green disabled-fog fallback color with black.

---

## [0.6.1] — 2026-12-02

### Auto-Retry for Full Servers
- **Smart Auto-Retry queue** with a top-anchored status pill across menus (`WAITING FOR SLOT` with live players/map/ping/elapsed timer, **Join Now**, and **Cancel**) and a compact non-intrusive HUD pill while playing on another server (localized in EN / RU / ZH-CN).
- **1-click entry points**: added **Wait for Slot** directly on `"Server is full"` disconnect notices, Server Browser toolbar / context menu / Game Info modal, and the **Friends Playing** card on the Home screen.
- **Fast & spam-safe polling**: caches A2S challenge tokens per server (1 UDP packet per 1.5s poll), connects immediately with zero countdown as soon as a slot opens, flashes the taskbar & chimes when unfocused, backs off politely on timeouts/rejects, detects reserved-slot caps (`amx_reservation`), and cancels automatically on fatal errors (bad password, ban, map mismatch).
- **Server connection & history fixes**: fixed reversed IPv4 byte order in server connect notifications (fixing Server History / Reconnect addresses) and ensured pending HTTP/FastDL downloads cancel cleanly on new `connect` / `disconnect` commands.

### Vanilla-Exact Split-Loop Demo Recording (Demo Scanner Parity)
- **Strict engine-tick demo synchronization**: locked demo record timestamps in Split-Loop mode to the physics tick clock, double-buffered demo view snapshots so extra visual frames (`r_fps_max` > `fps_max`) never overwrite recorded viewangles, and reconciled local weapon event angles and `r_fps_smooth 1` punchangles with the committed engine tick — eliminating false positives in external demo scanners (such as `SPEEDHACK TYPE 1`, `FPS HACK TYPE 1`, `AIM TYPE 8/10`, and `NO SPREAD TYPE 1/2`) while preserving full visual FPS smoothness.

### HUD & Radar
- **Radar during sniper zoom**: kept the radar visible above the sniper scope vignette (AWP, Scout, AUG, SG550, G3SG1), matching classic Counter-Strike 1.6 behavior.

---

## [0.6.0] — 2026-12-02

### Demo Recording Overhaul (Zero-Stutter I/O, Own Voice & Engine-FPS Parity)
- **Async buffered demo writer**: demo packet and frame writes now stream through a double-buffered background writer with batched disk flushes instead of synchronous per-frame writes, eliminating demo-recording micro-stutters on older drives and auto-recording servers while keeping standard `demoheader.dmf` compatibility.
- **Record own voice in demos** (`hnsru_demo_record_voice`, default `1`, toggleable in **Options -> Audio**): captures your local Push-to-Talk voice packets into recorded POV demos so your own voice plays back cleanly without enabling `voice_loopback`.
- **Strict Engine-FPS demo recording**: POV demos under Split-Loop now record strictly at engine tick rate rather than visual render FPS, keeping recorded `.dem` files compact and 100% vanilla-accurate.

### Fast Demo Playback, Keyframe Seeking & Demo Bar UX
- **Faster demo loading & seeking**: replaced per-frame heap allocations with a zero-copy flat-offset demo index and added a live engine **keyframe snapshot cache** with time-budgeted **silent fast-seek** (suppressing intermediate sounds, temp entities, decals, and HUD flashes while seeking, with a `SEEKING` badge on the Demo Bar).
- **Demo Bar & Scoreboard UX fixes**: restored mouse cursor interaction on the Demo Bar (`F2`) during demo playback, stopped `+showscoreboard` from hiding the Demo Bar or snapping the cursor to the center of the screen on POV demos, and switched timeline scrubbing to smooth drag-preview with seek on release.

### Streamlined Push-to-Talk (Anti-Stutter Voice)
- Added **Streamlined Push-to-Talk** (`voice_always_sample_mic`, default `0`, toggleable in **Options -> Audio**): keeps the Steam voice capture stream warm while active on a server and discards idle buffers locally, eliminating `+voicerecord` micro-stutters on affected microphone setups while still transmitting audio strictly while the Push-to-Talk key is held.

### Video Content Options & Console Substring Autocomplete
- Added **Enable HD models if available** (`cstrike_hd`) and **Allow custom addon content** (`cstrike_addon`) toggles in **Options -> Video** (localized in EN / RU / ZH-CN).
- Upgraded **Developer Console** autocomplete (`Tab` and suggestion list) from prefix-only to case-insensitive **substring** matching (with prefix matches ranked first) so any CVar or command can be found by a fragment of its name.

---

## [0.5.2] — 2026-12-02

### Nightvision & Lighting Fixes (KZ Fullbright + Vanilla NVG)
- Fixed **KZ / Kreedz / AMXX nightvision** (`SVC_LIGHTSTYLE(0, "#")` / `"#OFF"` and any lightstyle character `< 'a'`) turning the map and models pitch black instead of fullbright — now matches vanilla GoldSrc overflow lighting behavior on both world lightmaps and studio models.
- Restored **vanilla CS 1.6 nightvision** (`NVGToggle`) dynamic light illumination in dark areas by reusing a dedicated dlight key instead of dropping NVG dlights, avoiding dlight pool exhaustion at high FPS.

### Gameplay, FOV Security & Controls
- Eliminated the **high-FOV wall/ceiling peeking exploit** by dynamically tightening the camera near plane across all FOV values (`10..179`) and aspect ratios while preserving Reversed-Z depth precision.
- Restored classic CS 1.6 **ESC + LMB grenade hold**: opening the in-game ESC pause menu no longer clears held engine keys (Console, Options, Server Browser, Buy, and Team menus still clear held keys safely).

### HUD, Scoreboard, Options & Console Fixes
- Added a **Hide / Show Jump Stats** toggle for the Tab scoreboard — toggle directly from the scoreboard (with automatic scoreboard re-centering and a `+ STATS` restore button) or via **HUD Editor** (`Jump Stats` visibility & HUD Share Code support, localized in EN / RU / ZH-CN).
- Fixed **No-Box** HUD frame mode flashing a red panic box behind the round timer under 60 seconds, as well as background leaks on low-health capsules, voice pills, spectator pills, and teamkill feed rows.
- Fixed **decimal CVars** (`volume 0.01`, `MP3Volume`, `hnsru_vol_*`, `r_saturation`, `cl_crosshairsize`, `cl_radar_scale`, etc.) silently rounding or resetting to `0` on startup, closing Options, or exiting the game due to range-slider step quantization; reduced `volume` and `MP3Volume` slider step to `0.01`.
- Fixed **Developer Console** printing delayed uncolored (`con_color`) duplicate chat messages whenever the legacy 5-line chat buffer scrolled.

---

## [0.5.1] — 2026-12-01

### Direct3D 11 Fallback & Legacy GPU Compatibility
- Added a full hardware **Direct3D 11** fallback backend (`Feature Level 10_0 .. 11_1`, offline-compiled DXBC SM 4.0 shaders, dynamic `d3d11.dll`/`dxgi.dll` loading) that activates automatically whenever Direct3D 12 and Vulkan are unavailable — restoring full hardware-accelerated rendering on older GPUs such as GeForce GT 730 (Fermi/Kepler), GTX 400–700, Intel HD 3000/4000, and AMD HD 5000+.
- Enabled **DXBC Shader Model 5.1** in `SDL_GPU` Direct3D 12 so SM 5.1 GPUs run natively on D3D12 without requiring SM 6.0 DXIL.
- Added **Direct3D 11** to **Options -> Video -> GPU Backend** and added `-d3d11` / `-dx11` launch flags, improved startup GPU error details, and updated launcher video-recovery to reset `GpuBackend` to `auto`.

### CS2 1-to-1 Crosshair & Share Code Compatibility
- Added full import/export support for live 46-character **CS2 (`CS...`)** share codes (paste pro-player CS2 crosshairs directly) alongside legacy **CS:GO (`CSGO-...`)** codes.
- Added pixel-exact CS2 crosshair mode (`hnsru_crosshair_cs2`), all 10 styles (`cl_crosshairstyle 0..9`), custom Full/Half RGBA outline color & alpha, CS2 sniper scope dot color support, and localized **Options -> Crosshair** controls.

### Manual Opt-In Updates (No Silent Auto-Update)
- Disabled silent background downloading and automatic binary restart/replacement.
- Update checks are now strictly read-only: when an update is available, you can read the full changelog (**Notes**), open the release page on **GitHub**, dismiss the banner, or explicitly click **Download** and **Restart & Apply** (Ed25519 + SHA-256 verified) whenever you choose.

---

## [0.5.0] — 2026-12-01

### Multi-Language UI Localization (`EN / RU / ZH-CN`)
- Localized all 18 RmlUi interface screens (Main Menu, Topbar, Options, Server Browser, Demos, HUD & HUD Editor, Scoreboard, Buy/Team Menus, Chat, Console, Loading Screen, MOTD, Connect) into **English**, **Russian**, and **Simplified Chinese**.
- Added automatic OS language detection on first launch (`hnsru_lang "auto"`) with instant live language switching (no restart required) from **Options -> Player** or the compact **EN / RU / 中文** topbar quick-switcher.
- Added external runtime JSON dictionary override support (`<exe_dir>/hnsru_lang/*.json` and `<gamedir>/hnsru_lang/*.json`), Unicode CLDR pluralization, and bilingual UTF-8 **Options** search across localized labels and CVar names.
- Polished Cyrillic and CJK typography and layout spacing across the topbar and HUD Editor.

### Vulkan Backend, MSAA, Reversed-Z & Composite Post-FX
- Enabled the native **Vulkan** GPU backend alongside Direct3D 12 with a **GPU Backend** selector (`Auto` / `Direct3D 12` / `Vulkan`) and `Restart Required` badge in **Options -> Video**.
- Added live hardware **MSAA** (`r_msaa 0/2/4/8`) and **Alpha-to-Coverage** (`r_msaa_a2c`) for smooth edges on world geometry, grates, ladders, and masked models without restarting.
- Switched 3D depth buffering to **Reversed-Z** (`[1.0 -> 0.0]` on `D32_FLOAT`) across world geometry, viewmodels, skybox, and decals to eliminate far-distance Z-fighting.
- Added a pre-UI **Composite Post-FX** shader with **Bayer 8x8 Dithering** (`gl_dither`), **Color Saturation** (`r_saturation`), and post-gamma correction (`r_post_gamma`).
- Added **Unfocused FPS Limit** (`r_fps_unfocused`, default `60`) to save GPU/CPU power when Alt-Tabbed while preserving Split-Loop physics, and restored the `1000` render FPS ceiling.

### Renderer Performance Optimizations
- Added conservative 128x64 SSE2 **CPU Software Occlusion Culling** (`r_occlusion`) with zero false-occlusion guarantees to skip hidden studio models and brush entities on heavy maps.
- Added static device-local **BSP index buffers** with draw-run coalescing and CPU backface culling for brush models.
- Added load-time **Studio submesh sorting** by material/bone palette and O(1) static prop bone matrix caching.
- Upgraded the **GPU texture registry** to O(1) 16-bit-safe generation handles with FIFO reuse and cached samplers, plus case-insensitive `SKY`/`SCROLL` texture markers.

### Windowing & Texture Filtering Fixes
- Eliminated the brief windowed black flash during startup and exit after the SDL3 migration by deferring `SDL_ShowWindow` until the final video mode is applied and hiding the window before fullscreen/GPU teardown.
- Fixed `gl_texturemode` reverting to `GL_NEAREST` after restart when legacy `r_prefertexturefiltering "0"` existed in `config.cfg`: `gl_texturemode` now wins within the same command frame and bidirectionally syncs `r_prefertexturefiltering`; `r_prefertexturefiltering 1` also no longer resets Bilinear back to Trilinear. Added `gl_texturemode` to `hnsru_user.cfg` fallback and added `GL_NEAREST` to the **Options -> Video** dropdown.
- Fixed legacy `Mod_LoadTextures` clobbering `gl_filter_min` on map load so world and studio textures immediately honor `gl_texturemode`.

---

## [0.4.1] — 2026-12-01

### Renderer Fixes
- Fixed standalone external `.bsp` brush models spawned by server plugins (such as BlockMaker / Surf ramps and custom `.bsp` props) rendering invisible while keeping collision: external `mod_brush` models now cache their own GPU vertex buffers, textures, and lightmap atlases independently of the main map (`g_worldmodel`), support `.bsp` models compiled without lightmaps, and free GPU resources cleanly on level change.

---

## [0.4.0] — 2026-12-01

### SDL3 + SDL_GPU Renderer Migration (Direct3D 12 / Vulkan)
- Migrated the entire client — windowing, input, audio, 3D world/studio renderer, 2D overlay/HUD, BSP minimap radar, and RmlUi interface — from SDL2 + OpenGL to **SDL3 + SDL_GPU** (Direct3D 12 default on Windows 10/11, Vulkan via `-vulkan`) with zero `opengl32.dll` dependency.
- All shaders are precompiled offline from HLSL SM 6.0 to DXIL and SPIR-V (no runtime shader compilation stutters or external compiler DLLs); removed the obsolete `r_gl3` CVar and toggle.
- Ported `hnsru_reflex` Low-Latency frame pacing to native `SDL_GPU` (`SDL_SetGPUAllowedFramesInFlight` + `SDL_WaitForGPUSwapchain`), with safe frame-boundary deferral for VSync and latency queue changes.
- Optimized D3D12 frame pacing by streaming RmlUi geometry through persistent vertex/index buffers, using a 4 MB per-frame bump-allocated upload buffer, batching texture mip-chain uploads, and fixing D3D12 anisotropic sampler rules.
- Fixed world lightmap `brightness` / `gamma` scaling so map brightness responds accurately together with viewmodels and models.

### 1440p / 4K High-DPI, Multi-Monitor & Fullscreen Fixes
- Added **Per-Monitor V2 DPI Awareness** (`hnsru.manifest`) and dynamic per-monitor `SDL_GetWindowDisplayScale` scaling in RmlUi: eliminates blurry/pixelated DWM bitmap stretching on 1440p/4K monitors at 125%–200% Windows scale and keeps text razor-sharp when dragging windows between displays (fixes #3).
- Enumerated display modes across all connected monitors and resolved desktop size from the window's active display so `2560x1440` and higher native resolutions always appear in **Options -> Video**.
- Fixed CLI flags (`-window`, `-w`, `-h`) overwriting saved fullscreen/resolution settings in the registry, and fixed startup/secondary-monitor fullscreen window sizing.

### Scoreboard HP & Grouped Friends Playing
- Added a dedicated **`HP` / `DEAD`** column (`PLAYER | VOICE | HP | K | D | MS`) to the Scoreboard with color-coded left-accent pills (green `≥ 60`, amber `30–59`, red `< 30`, muted `DEAD`, `-` when hidden by server) and slightly widened the scoreboard horizontally.
- Redesigned **Friends Playing** to group Steam friends by server (`N friends · M servers`, server name, `players/max`, ping, wrapped `[avatar] Name` chips, map name, **`Info`** button opening the live Game Info modal, and one-click **`Join`**).
- **Friends Playing** is now also accessible directly in the in-game **ESC Pause Menu** (docked on the right side).

---

## [0.3.1] — 2026-11-30

### Movement, Camera & Spectator Fixes
- Restored native GoldSrc `oldz` stair/unduck height smoothing (`150 u/s`) when releasing crouch across all `r_fps_smooth` modes.
- Fixed Run Boost camera shaking by aligning `pparams->smoothing` with Steam `hw.dll` (`cl.pushmsec`) and bypassing remote player damping on the ground player during Run Boost.
- Fixed 3rd-person and Free-Look spectator player jitter (`cl_spec_interp`) and spectator radar tracking.
- Fixed black studio models placed at `origin (0, 0, 0)` (`arte_dela` / `arte_mon`) and refined single-team Scoreboard layout.

---

## [0.3.0] — 2026-11-30

### Panorama Clean UI & Vector SVG Overhaul
- Unified Panorama Clean dark/gold styling across Main Menu, Developer Console, Loading Screen, Options, Server Browser, and MOTD (removed legacy cyan accent bars and neural-slop badges).
- Vectorized the HNSRU bear emblem and replaced raster UI icons with native crisp SVGs (`rmlui[svg]` + `lunasvg`) across navigation, server browser favorites (star toggle & security shield column), window close controls, and actions.
- Added a Star Favorites toggle column and properly aligned status/VAC shield icons in the Server Browser.

### HUD Defaults, NetGraph Editor & Scoreboard
- Set **Rounded Box** (`rounded-box`) as the default frame style for all HUD elements when unconfigured — including **FOG Notification**, Speedometer, Chat, Vitals, Ammo, Timer, FPS, Killfeed, Spectator Banner, Scoreboard, and NetGraph (per-element `Box` / `Rounded` / `No-Box` overrides remain in the HUD Editor).
- Added **NetGraph** (`hud-el-netgraph`) to the HUD Layout Editor with full positioning, X/Y resizing, frame style selection, visibility toggle, reset, and share-code round-tripping.
- Added `hnsru_hud_pre` CVar and Options toggle for the Prestrafe readout.
- Redesigned Scoreboard layout: placed team scores (`T` / `CT`) above team columns, eliminated overlap with Jump Stats, turned Spectators into compact inline chips, applied automatic display DPI compensation, and made player names brighter and tinted in team colors.

### Updater & Settings Persistence Fix
- Fixed a race condition and missing flush where in-game settings (`config.cfg`, `hnsru_user.cfg`, pending Options inputs, HUD layout, window layouts, and favorites) could fail to save or get overwritten when restarting via `Update & Restart` or auto-apply: all persistent settings are now flushed synchronously before swapping binaries and launching the updated executable, and parent shutdown wait timeout was raised to 20s.
- Added `viewmodel_fov`, `cl_spec_interp`, and `cl_disablehtmlmotd` to `hnsru_user.cfg` protection.

---

## [0.2.3] — 2026-11-29

### FOV & Mouse Sensitivity Fixes
- Fixed mouse sensitivity being altered by non-zoomed FOV values (`default_fov` or server `SetFOV >= 89`): zoom sensitivity scaling now applies strictly while scoped (`m_iFOV < 89`).
- Aligned world FOV, viewmodel FOV, and Hor+ widescreen math with classic CS 1.6 widescreen patches (`gl_widescreen_yfov` enabled by default, Hor+ applied on all non-4:3/5:4 aspect ratios when unzoomed, disabled during sniper zoom, and consistent 4:3 Hor+ viewmodel projection across both GL3 and legacy OpenGL).

---

## [0.2.2] — 2026-11-29

### Video & Viewmodel Customization
- Restored customizable **Field of View** (`hnsru_fov`, `10..179`, default `90`) and **Viewmodel FOV** (`viewmodel_fov`, `10..179`, default `90`) sliders in **Options -> Video**, wired across both the OpenGL 3.3 and legacy OpenGL renderers as well as the radar FOV cone while preserving sniper scopes, `zoom_sensitivity_ratio`, and server `SetFOV` overrides.
- Added **Hide Viewmodel** (`hnsru_hide_viewmodel`) dropdown in **Options -> Video** with `0` (Show), `1` (Hide All), and `2` (Hide Knife Only, supporting both stock and custom knife models across GL3 and legacy GL).

---

## [0.2.1] — 2026-11-29

### HUD & Chat Fixes
- Fixed pressing `Escape` not closing the in-game chat input (`say` / `say_team`): if a chat context menu is open, the first `Escape` closes the menu and the next closes chat.
- Fixed FOG notification `CMDS` undercounting scroll commands compared to TAB Jump Stats (`AVG SCROLLS`): `CMDS` now tracks the full 31-tick pre+post jump/duck scroll pattern live during air ticks and finalizes to the exact jump scroll count.

---

## [0.2.0] — 2026-11-29

### UI Redesign, Backdrop Blur & Home Screen
- Redesigned the main menu and pause overlay in a Momentum-inspired style with a persistent topbar, fullscreen docked Servers/Demos/Options panels, OpenGL 3.3 Dual Kawase backdrop blur, and a procedural ambient background shader.
- Added **Client Updates & Changelog** and **Steam Friends Playing** (with avatars and one-click Join) widgets on the home screen.
- Upgraded UI and HUD typography with pixel-snapped glyph rendering, sRGB stem-darkening, and `Bebas Neue Momentum`, `Roboto Mono`, and variable `Open Sans` fonts.

### HUD Layout Editor & HUD Improvements
- Added visual alignment grid, snap-to-grid/center/edges, hide/show eye toggles, and `HNSRU-HUD` layout share codes (v2).
- Added interactive corner and edge drag-resize with independent X (width) and Y (height) sizing plus grid/center snapping when `Snap` is active, and raised per-element max scale from `2.00x` to `4.00x`.
- Split **FOG Notification** out of Speedometer into its own independent HUD editor element.
- Cleaned up the top spectator banner (player name + team accent only), moved spectated player HP into the main Vitals HUD (even when observer `HIDEHUD_HEALTH` is set), added HP > 255 support from `clientdata_t`/`HealthInfo` and multi-digit classic HUD numbers, and display `∞` when `FL_GODMODE` is set or HP >= `100000`.

### Chat, Console & Options UX
- Added character-level text selection (`Ctrl+C`/`Ctrl+V`/`Ctrl+A`) and right-click `Copy`/`Cut`/`Paste` context menus across the console, chatbox, and UI text inputs.
- Added dynamic `con_color` chat styling, team-colored target IDs, merged **Apply Live** into **Save config.cfg**, trimmed trailing float zeros, fixed console `Tab` cycling and input leakage, and enabled offline server filtering in the server browser.

### Audio & Physics
- Opened SDL2 audio at the native WASAPI device sample rate with a drift-free Catmull-Rom resampler to prevent crackling on USB/Focusrite interfaces.
- Fixed the CS 1.6 duck hull upper bound (`maxs.z = 32`) for boost/headstand physics parity.

---

## [0.1.9] — 2026-11-29

### UI & Fonts (CJK Support)
- Added Windows system fallback fonts for Simplified/Traditional Chinese, Japanese, Korean, and nickname symbols (`msyh.ttc`, `msjh.ttc`, `YuGothR.ttc`, `malgun.ttf`, `seguisym.ttf`, with `.ttc` support and dynamic `%WINDIR%\Fonts` detection), fixing missing-glyph boxes (`□□□□`) across the server browser, chat, scoreboard, killfeed, and console without increasing executable size.

### Windows Packaging & Releases
- Embedded an explicit Win7–Win11 `asInvoker` application manifest and synchronized `hnsru.exe` PE version metadata automatically with the release version.
- Added a `hnsru-vX.Y.Z-win64.zip` archive alongside `hnsru.exe` on GitHub Releases for smoother browser downloads.

---

## [0.1.8] — 2026-11-28

### Renderer & Models
- Fixed `cl_minmodels` (`cl_min_t`, `cl_min_ct`, and VIP model override) not applying when the OpenGL 3 renderer (`r_gl3 1`) is enabled, including bone-merged player attachments and dead player bodies.

---

## [0.1.7] — 2026-11-28

### Vanilla Client Compatibility
- Fixed `custom.hpk` serialization to use the 32-bit GoldSrc on-disk layout (`144` bytes per entry) so launching vanilla 32-bit `hl.exe` after `hnsru.exe` no longer triggers a `FileSystem_Stdio.cpp:147` assertion crash.

---

## [0.1.6] — 2026-11-28

### Performance & UI
- Eliminated scoreboard frame spikes on full 32-player servers by pooling scoreboard DOM rows, throttling UI refresh updates, and flattening the scoreboard card layout (reducing worst-case UI frame times from ~114 ms to ~4 ms).

### Sprites & Voice HUD
- Restored the overhead voice speaker sprite (`sprites/voiceicon.spr`) above talking players.
- Fixed `MOVETYPE_FOLLOW` sprites (such as AMXX flash-status sprites above blinded players) not appearing or rendering with incorrect depth/angle inheritance in the GL3 renderer.

---

## [0.1.5] — 2026-11-28

### Performance & Diagnostics
- Deferred automatic config saving (`config.cfg` / `hnsru_user.cfg`) out of active gameplay and removed synchronous write-through disk flushes to prevent mid-game disk stalls.
- Extended `hnsru_perf_debug` to capture freezes over 1 second (up to 30s), log immediate `hnsru_stall:` breakdowns for any frame spike >= 50 ms, and account for all engine loop phases.

---

## [0.1.4] — 2026-11-27

### Stability & Models
- Fixed an intermittent crash during gameplay when rendering world/weapon models after a player or corpse goes off-screen (added missing player-state reset and animation sequence/group bounds validation).

---

## [0.1.3] — 2026-11-27

### Engine & Custom Maps
- Fixed crashes when connecting to KZ and custom servers with split-texture (`*T.mdl`) or non-standard `.mdl` files, and increased the 64-bit engine memory pool limit to 256 MiB.

### MOTD & Server Compatibility
- Fixed false `Kicked :"protector_detected"` kicks on DopBan-protected servers: MOTD now preserves explicit `http://` pages instead of forcing HTTPS upgrades, allows MOTD cookie verification to finish in the background when the MOTD window is closed quickly, and keeps MOTD cookies working inside embedded frames.

---

## [0.1.2] — 2026-11-27

### Renderer & Large Maps
- Fixed `Out of memory` crashes (`csgl3`) when loading large KZ maps: replaced fixed-size renderer memory blocks with dynamically growing arenas, fixed a per-map level allocation leak, and raised lightmap atlas, surface, and texture limits.

---

## [0.1.1] — 2026-11-27

### Audio & Voice
- Improved SDL2 audio buffering and underrun recovery to eliminate crackling and stuttering; `soundinfo` now displays SDL callback frames and underrun count.
- Added optional background audio/voice muting when unfocused (`snd_mute_losefocus`, enabled by default, configurable in **Options -> Audio**).

### Window & Alt-Tab
- Fullscreen mode now properly minimizes to the taskbar on Alt-Tab instead of staying behind other windows.

### HUD, Menus & Console
- Fixed AMXX menus closing when switching to Spectator.
- Repositioned the HUD Layout Editor toolbar below the `Spectator Banner` so it can be grabbed directly with the mouse, and made the toolbar draggable by its header.
- Developer console now preserves scroll position when scrolled up during active chat/logging and resumes auto-scrolling when returning to the bottom or submitting a command.

### Performance
- Reduced dynamic HUD rendering cost and optimized high-FPS frame pacing CPU overhead.

---

## [0.1.0] — 2026-11-26

### Initial Public Release (x64)
- **64-bit Split-Loop Engine**: 500+ visual FPS with authentic 100/133 Hz movement physics (`fps_max`, `fps_override`).
- **Tactical Glass Visor UI & HUD Editor**: Modern RmlUi interface, interactive scoreboard with Steam avatars & jumpstats telemetry, crosshair customizer, and full drag-and-scale HUD Editor.
- **Low-Latency Input (`Reflex-Lite`)**: Adaptive GPU/frame pacing (`hnsru_reflex`).
- **OpenGL 3 Renderer (`r_gl3`)**: Modern hardware-accelerated renderer with optional classic fallback.
- **Audio & Voice**: Smooth volume ramping, soft clipping, category volume controls, and high-resolution Steam voice (`voice_hq`).
- **Networking & Server Browser**: Multi-threaded A2S server browser and multi-host FastDL downloads.
- **Auto-Updater**: Signed release and `-beta` update channels with in-game patch notes (`hnsru_changelog`).
