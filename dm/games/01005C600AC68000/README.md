# Valkyria Chronicles 4 (`01005C600AC68000`)

Base game 1.0.0 (v0), SDK 4.5.0. Sega's Fenrir engine on NVN, with CRIWARE (CPK archive, USM movies through NintendoSDK_movie). Modules `main`, `subsdk0` and `sdk`.

## Status

1.0.0 boots on a Retroid Pocket Nova with Turnip 27.0.0-R2 and with Qualcomm's own driver (676.53) through the intro movie, the title, New Game, the opening movie and the briefing to the first player control in the first battle's tutorial (Action Mode), at the game's own 30 fps. From boot to that point the log has 0 "not in the shader library" lines and the host dumped no new shader (`DM_NVN_SHDUMP`), on both drivers. No crash, no `[RED]` line, no device lost.

TIER B (to fill from the user's run): what was played past the first scene, how long, both drivers.

## Tested on

- Retroid Pocket Nova (QCS8550, Adreno 740, 8 GB; the log says 7.0 GiB RAM, Android 13 / SDK 33), Turnip 27.0.0-R2 (Mesa 27.0.0-devel git-2648b2059f, driver ID 18), fresh pipeline cache: boot to the first player control in the first battle's tutorial, 737 s. 29.9 fps median over 147 five-second windows (the slowest 23.4 fps, the first 5 s of the boot); frame interval p99 median 38.4 ms, slowest frame 132.8 ms; GPU busy p90 at most 12.1 ms; 205 graphics pipelines, 0 failed; memory footprint peak 1,324 MiB.
- Same phone, Qualcomm's own driver (Adreno Vulkan driver build 69e13475cb, compiler E031.41.03.47, 676.53, driver ID 8), fresh pipeline cache: the same route, 528 s. 29.9 fps median over 105 windows (slowest 23.4 fps, boot); frame interval p99 median 38.7 ms, slowest frame 133.5 ms; GPU busy p90 at most 14.9 ms; 123 graphics pipelines, 0 failed; memory footprint peak 1,070 MiB.
- `device_smoke.py` with the same APK as baseline and candidate (Turnip 27.0.0-R2, warm-up and runs A and B, 400 s each): PASS; frame 11,986 / 12,004 at 400 s, 29.9 fps, frame time p50/p95 33.4/36.3 ms and 33.3/35.9 ms; 0 shaders not in the library.
- TIER B (to fill from the user's run): Turnip 27.0.0-R2 fresh cache, minutes of play past the first scene, what was played (battles), median and slowest frame time and game speed at 30 fps, memory peak; the same for Qualcomm's own driver; physical pad; handheld / docked.

## Builds

| Version | Display | `main` build ID | `subsdk0` build ID | `sdk` build ID |
|---|---|---|---|---|
| v0 (base) | 1.0.0 | `3758602aa47add37a4a44b2ec770adce` | `73f98f5f7a34d4c520bda7c1a19cd9bd` | `d95547528dcd684e2813ec83d338a472` |

## What it needs

| Setting | Where | Why |
|---|---|---|
| `address_space 39` | `game.tsv` | The NPDM declares a 39-bit address space (flags byte 0x07). |
| `mem_reserve`, `mem_alias` | `game.tsv` | The survey's values (`dm/games/profile_guess.py`), not sized from a device run yet. |

## Frame rate

Game owned: the game sets its present interval to 2 itself (log: `the game sets present interval 1 → 2 (from main+0x64c2f8)`) and presents at 30 fps on both drivers. The profile has no frame-rate row. The host's 60 fps present cap is not applied: `present cap 60 fps not applied: this main has neither a frame step nor an engine frame limit the host writes that fixes the rate, so the game's own present interval stays`.

TIER B (to fill from the user's run): median and slowest frame time and game speed at 30 fps (camera-turn method), per driver.

## Files and shaders

- RomFS: `FEN_0000.CPK` (11.45 GB, 27,458 entries, most CRILAYLA-compressed) and three small CPKs.
- `shader_split.py`: 6,870 shaders (3,435 vertex, 3,435 pixel), 0 `[RED]` lines: 6,712 in `FENRIR_SHADER_NEW_NX64_.HSG` (an HSPK package; each shader is an NSGZ blob, a gzip stream of one BNSH file; `ssr_hspk.py`) and 158 in `main` (the same NSGZ blobs; `ssr_nsgz_main.py`). 3,593 vertex / pixel pairs: 3,356 from the package's technique tables, 79 neighbour pairs in `main`, plus a pixel cover for `main`'s vertex shaders. `shader_files.tsv`: `FEN_0000.CPK`.
- The full split from the dump took 379 s on the PC (J=8). The targeted split (`DM_SPLIT_TARGETED=1`) took 2 s; its four tables match the full split's byte for byte.
- The pack translated all 6,870 shaders; `spirv-val` passed every module (7,193); library 49.1 MB.
- The 12 add-ons hold one CPK each with no shaders (every entry decoded: no NSGZ, HSPK or BNSH).

## Open

- Battles played to the end, 10 minutes or more of play past the first scene, and the memory peak of that play: from the user's run (TIER B above). Only boot to the first tutorial's player control is checked.
- Physical pad: the runs above pressed buttons through `DM_CTL`; the phone's own buttons and sticks are not checked yet.
- Handheld and docked mode: not checked.
- The 12 add-ons (DLC): not given to the game in any run.
- 60 fps: not offered (a later change).
- Memory keys under `# guess`: the footprint peak above (1,324 MiB) is from boot to the first tutorial only.
- The neighbour pairs in `main`: inferred from the order the game first used its shaders. From boot to the first tutorial no shader was missing; later scenes are not checked.
