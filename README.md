# Lasur Engine + Lasur Shooter

Own 3D engine in C++ (own math, own rigid-body physics, own character controller, own OpenGL 3.3 loader) and a shooter on top of it.
Own Win32 + WGL platform layer, nothing else is linked (the SDL bootstrap backend is gone since step 7.7). No third-party code is left in the tree: text is drawn with our own textured font (assets/font_atlas.tga + .metrics, baked by tools/font_bake.cpp from an OFL font through Win32 GDI; run build_font_bake.bat).

## Quick start (Windows)
Logs: `lasur.log` (and `lasur.log.prev` = previous run) appear next to `lasur_game.exe`, in the folder the game was started from.
Run `play.bat`: it builds the game and starts it. Or `build_game.bat`, then `lasur_game.exe`.
**One command to check everything: `test_all.bat`** - builds and runs every test, the audit and the game build, and writes ONE report: `test_report.log`.

## If the game does not start
- **Error 0xc000007b** or "DLL not found": run `check_dlls.bat` in the game folder. Usually Windows found `libstdc++-6.dll`, `libgcc_s_seh-1.dll` or `libwinpthread-1.dll` in the wrong place or in the wrong bitness.
  `build_game.bat` links the MinGW runtime into the exe and the audit (`audit.exe --exe lasur_game.exe`) lists the DLLs the exe imports; an old `SDL3.dll` next to the exe is deleted by the build.
- "OpenGL 3.3 core context failed": update the GPU driver.

## Layout
- `engine/` - the engine (header-only)
  - `emath.h` math | `physics.h` rigid bodies (spatial-hash broadphase, SAT + face clipping, warm starting, sleeping, layered raycast, impulses) | `character.h` capsule character controller | `scene.h` entities (health, damage), camera, raycast
  - Platform layer: `platform.h` (interface + contract), `platform_win32.h` + `wgl_types.h` (the backend: window, message loop, WGL 3.3 core context, own GL loader, Raw Input, QueryPerformanceCounter, vsync, windowed / borderless / exclusive fullscreen), `win32_keymap.h` (physical scancodes, L/R Ctrl/Alt, AltGr fake-Ctrl filter), `display_modes.h` (mode list helpers), `platform_types.h` (keys, events, input codes). The game never includes Win32 headers directly.
  - Input layer: `input.h` (key/mouse state with edges, rebindable actions), `ini.h`, `files.h`, `log.h` (writes `lasur.log`, previous run in `lasur.log.prev`; `LOG_INFO/WARN/ERROR`, `LOG_WIN32_ERROR`)
  - Rendering: `gl_loader.h`, `render_gl.h` (scene with back-face + frustum culling, sky, pixel-wide debug lines, first-person weapon pass, GPU timer), `shapes.h` (rects, lines), `font_atlas.h` / `font_text.h` / `font_gl.h` / `ui_text.h` (textured font, Cyrillic, one draw call per text layer); `debug_draw.h` (lines, boxes, spheres, capsules with lifetimes); `frustum.h`, `frame_stats.h`; `render_soft.h` is an unused CPU rasterizer (own code, no longer wired to anything)
- `game/` - the game: `main.cpp` (Menu / Playing / Paused / Settings, hitscan firing, HUD), `level.h` (arena, targets), `weapon.h` (pistol and the fire / reload state machine), `viewmodel.h` (the first-person pistol), `player_health.h` (health, fall damage), `settings.h`, `settings_menu.h`
- `scripts/` + `docs/LANGUAGE.md` - **Lasur Script**, the engine's own scripting language (`engine/script.h`: compiler + VM, header-only, std only; `game/script_api.h`: the engine API for scripts; `scripts/game.ls`: arena, targets, debris and the pistol numbers as a script). Test: `build_script_test.bat` (also in `test_all.bat`)
- `tools/` - `audit.cpp` (dependency audit: includes, libraries, DLL imports, shipped files) and `audit_allow.txt` (its allow-list)
- `tests/` - headless: `physics_test`, `character_test`, `input_test`, `combat_test`, `keymap_test`, `display_test`; need a desktop: `win32_window_test`, `win32_gl_test`, `win32_input_test`, `win32_fullscreen_test`, `render_test` (culling, weapon pass, GPU timer), `game_smoke_test` (synthetic events through the real game), `sysinfo` (machine description for the report)

## Build and test (Windows, MinGW)
`test_all.bat` (everything, one report `test_report.log`) | `build_game.bat` (runs the audit before and after) | `build_tests.bat` (headless suites only) | `build_audit.bat` | the single-test scripts `build_window_test.bat`, `build_gl_test.bat`, `build_input_test.bat`, `build_fullscreen_test.bat`, `build_render_test.bat`, `build_smoke_test.bat` for debugging one thing.

## Game controls (all rebindable in SETTINGS; saved to `settings.ini` next to the exe)
Menu: Enter play, S settings, Esc quit (buttons are clickable).
Playing: WASD move, Shift sprint, Space jump, mouse look, **LMB fire the pistol (12 rounds)**, **R reload**, RMB throw a ball, G throw a box, B place a box,
V noclip (E/Q up/down), T +100 bodies, F5 reset the level, F3 debug overlay, **F4 show colliders**, F12 screenshot (shot.ppm), Esc pause.
Shoot the 8 orange targets (3 hits each); bullets also push boxes and balls.
Settings: Up/Down select, Left/Right change, Enter (or click a slot) rebinds, Del / right click clears, Esc back. Mouse sensitivity, invert Y and field of view are there too.
Deleting `settings.ini` restores the defaults. A `settings.ini` from an older version keeps your numbers but gets the new default keys.
Debug: `lasur_game.exe --shot=play --size=640x360` saves `shot_play.ppm` (modes: menu, play, pause, stress, settings, rebind, fire, colliders, hurt, dead, timing).

See `PLAN.md` for the roadmap.
