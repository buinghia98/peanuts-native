# Horizon Chase 2 (`0100001019F6E000`)

Update 1.6.9 (v524288; the update package holds the full RomFS), SDK 14.3.1. Aquiris, published by Epic Games: Unreal Engine 4 (4.26 / 4.27 by its pak and config layout; `main` has no version string; `SF_GLSL_SWITCH_MOBILE` shaders), NVN, FMOD sound (`Master.bank`), one MP4 intro movie. Modules `main`, `subsdk0` (NintendoSDK_movie, which `main` imports from) and `sdk`. Five NROs in `nro/`, loaded through `nn::ro`: the Epic Online Services SDK (refused by the host, as for every game) and four KITT modules (rewritten with the pack).

## Status

**Plays on Android with Turnip: the title, menus and World Tour races (Florida, Saint Augustine; Vermont, Sunset at the Lake, Autumn Roads and Downtown Jam) draw right; every cap from 20 to 120 holds its frame rate (table below).** Made on a Windows PC on 2026-12-02 from the survey (`dm/games/profile_guess.py`). Boot to the title in about 20 s, no crash at the old 2.7 s point (the online subsystem cut works), the game plays offline (the Epic Online Services platform is refused; no sign-in asked), 0 shaders missing. A new game starts at the game's End-User License Agreement. With Turnip 27.0.0-R2, one launch raced 11 World Tour tracks in Florida, Vermont and California (about 45 min) with no crash. The system driver draws the same picture, but it crashes in races (see Open).

Frame-rate caps on the Retroid Pocket Nova with Turnip T30, in a race (median of the 300-frame timing blocks / slowest frame; game speed is the HUD race clock against the wall clock). The race clock runs at about 0.96 of real time in every mode, as on Nintendo Switch hardware:

| Cap | fps | Median / slowest frame | Game speed (against Game owned) | Run |
|---|---|---|---|---|
| 20 | 20.0 | 50.10 / 51.8 ms | 0.963 (1.001) | live switch, Fit |
| 30 | 29.9 | 33.40 / 43.6 ms | 0.962 (1.000) | live switch, Fit |
| 40 | 39.8 | 25.03 / 34.1 ms | 0.963 (1.001) | live switch, Fit |
| 45 | 44.8 | 22.22 / 34.3 ms | 0.962 (1.000) | live switch, Fit |
| 60 (default) | 59.7 | 16.70 / 24.8 ms | 0.961 (0.999) | cold start, Fit |
| 90 | 89.2 | 11.11 / 33.1 ms | 0.959 (0.997) | cold start, Full screen and Fill, panel at 119.7 Hz |
| 120 | 118.2-118.5 | 8.35 / 29.4-37.6 ms | 0.958 (0.996) | 3 cold starts, Full screen and Fill, panel at 119.7 Hz, 164 s of racing each |
| Game owned | 29.9 | 33.34 / 41.7 ms | 0.962 (1) | cold start, Fit |

- Frame rate: a limit of 20 to 120 fps, 60 by default, and Game owned (the game's own 30). Three reviewed `fpslocker` rows for main 1.6.9 hold `t.MaxFPS` at the cap, `rhi.SyncInterval` at 1 (60 / cap below 60) and `r.GTSyncType` at 1 (without it 120 stopped at about 82 fps).
- Screen shape: Game settings › Game options › **Full screen** (off by default; applies at the next start) and Display › Fill together give the game the screen's shape at height 1080 (4:3: 1440x1080): [`patches.py`](patches.py) and the option's three `option_patch` words make the game's `nn::oe::GetDefaultDisplayResolution` import stub answer 1920x1080, which the `aspect_plan` row rewrites. Seen right on the Nova's 4:3 screen with Turnip T30 (title, menus, World Tour map, car select, race HUD, pause, Settings); the third track card of a track list sits under the right-hand panel (cosmetic). With Full screen on, Handheld also draws 1920x1080. Fill needs a pack prepared with this profile.
- Race effects (speed lines, sparks, wheel spray) and the GPU particles at the start of Vermont › Autumn Roads drew right with Turnip T30, with 0 `[RED]` texel-buffer lines.

## Tested on

Retroid Pocket Nova (Qualcomm QCS8550, Adreno 740, 8 GB, Android 13):

| Driver | Where | Frame rate | GPU p50 | PSS |
|---|---|---|---|---|
| Turnip 27.0.0-R2 (Mesa 27.0.0-devel git-2648b2059f, driver version 0x6863063) | 2026-12-10, cap 60, panel at 60 Hz, empty pipeline cache: one launch, one World Tour race on each of 11 tracks (Florida 3, Vermont 4, California 4), about 44.5 min of racing, scripted play (throttle held, menus pressed by script) | 59.1 fps (launch average); frame time p50 16.67 ms, worst p95 window 23.2 ms; six frames of 2.1-3.0 s (inferred: track loads) | 5.6 ms | 2.67-2.78 GiB from the first race on, no climb (sampled every 3 min) |
| Turnip 27.0.0-R2 | 2026-12-10, cap 60, warm pipeline cache: 5 races played by hand, 12 min | 58.3 fps (launch average); frame time p50 16.67 ms, worst p95 window 25.1 ms | 5.6 ms | not sampled |
| Turnip T30 (PurpleVK 26.3.0-devel git-62ac221a33, driver version 0x6802063) | 2026-12-02 and 12-03: races at every cap (above) | as above | 3.1-4.3 ms | peak 2.56-2.73 GB |
| Qualcomm system (Driver Build 69e13475cb, driver version 0x802a4035) | 2026-12-10, cap 60, panel at 60 Hz, empty pipeline cache, scripted play, two launches: Florida › New Horizons, crash after about 2 min of racing; Vermont › Autumn Roads, Sunset at the Lake and Downtown Jam, then a crash in Beach Cleanup after about 15.7 min of racing (see Open) | second launch: 58.9 fps (launch average); frame time p50 16.67 ms, worst p95 window 21.0 ms | 7.5-8.0 ms | second launch: 2.14-2.29 GiB in the races |

The 2026-12-10 runs are this profile on `dev` `394d83b2`. Its smoke route (`smoke.tsv`) with `peanuts/scripts/device_smoke.py` on Turnip 27.0.0-R2: PASS, runs ABBA, reached 2/2 → 2/2, 59.7 fps, p95 18.5 → 18.4 ms (panel at 120 Hz); again PASS with the panel at 60 Hz.

## Builds

| Version | Build | `main` build ID | Shaders |
|---|---|---|---|
| 1.6.9 (`v524288`) | update | `e13f632fc2a66eebf39cb8e1a57fa417` | the tables are this version's |

## Open

- System driver: crashes in races; never seen with Turnip. On 2026-12-10 (empty pipeline cache) both launches crashed. On Florida › New Horizons, after about 2 min of racing: `CRASH sig=11 addr=0 pc=main+0x5120ce8` on `RHIThread`, with `main+0x2779aa8` in the backtrace. On Vermont › Beach Cleanup, after about 15.7 min of racing: `pc=0x8` on the app's main thread, in the performance overlay's text measuring. On 2026-12-02, two of two races on Florida crashed in the same caller (return address `main+0x2779ab8`, bad pointer `0x100000004`). A 2026-12-03 run raced about 5 min on Vermont › Downtown Jam with no crash. Cause not found.
- Prepare on a phone from the game files: not run; every device run used a pack prepared on a PC.
- 90 fps on a 120 Hz panel is uneven: frames alternate between one and two refreshes (about 66 % and 34 %).
- After a live cap change from 30 back to 120, the panel stayed at 60 Hz (a host or launcher matter); a start at 120 gets 120 Hz.
- Not looked at: World Tour regions after Florida, Vermont and California, Tournament and other modes; the main menu's Settings after a long stay; the caps other than 60, Fill and the GPU particles on the system driver; screen shapes other than 4:3.
- Memory: `mem_reserve` and `mem_alias` are the survey's Unreal 4 guess; no heap run. PSS peaks are in Tested on.

## Files and shaders

- One pak, `HorizonChase2/Content/Paks/HorizonChase2-Switch.pak` (2.27 GB, version 11, index not encrypted).
- The shaders are in two shader code archives inside it, `ShaderArchive-Global-SF_GLSL_SWITCH_MOBILE.ushaderbytecode` (588 shaders) and `ShaderArchive-HorizonChase2-SF_GLSL_SWITCH_MOBILE.ushaderbytecode` (2,836), each shader LZ4-compressed, so `uepak.py` decodes them without the game's Oodle (`shader_groups ShaderArchive-Global-=global ShaderArchive-=game`).
- **How the tables were made:** on a Windows PC, `shader_split.py` with `DM_UE_DECODE` on the update's RomFS and `main` read from the `.nup`, `J=8`: 3,313 shaders (compute 158, pixel 2,115, vertex 1,040; game 2,715, global 585, other 13), about 15 s. Run again with the current `shader_split.py` (2026-12-03): the four tables are the same, byte for byte.
- **Fast Prepare:** `shader_files.tsv` lists the two RomFS files the full split found shaders in (the KITT NROs; the Unreal archives are read from the decoded `ue_shaders` folder, not from a RomFS file). Full split with `DM_SPLIT_FILES` 17.0 s, targeted split with `DM_SPLIT_TARGETED=1` 1.6 s, both with the archives already decoded; the targeted split's four tables are the full split's, byte for byte.

## Memory

The survey's guess for Unreal 4 (as [LEGO 2K Drive](../0100739018020000/README.md)): `mem_reserve 0x1028000000`, `mem_alias 0x1000000000`, `mem_stack 0x10000000`, `app_pool 0xCD500000`; the NPDM declares 80 MB of system resource (`sys_resource 0x5000000`). Not checked by a heap run.

## Found on this game

- **Wheel spray drawn as noise (`sparse_plain_all on`).** In the first race the dust and grass spray behind the wheels drew as black and cream (or grey and cyan) noise on both drivers. The game streams uncompressed `SPARSE` textures in plain pools (for example a 128x512 and a 1024x256 texture of format 0x1, a 256x256 of format 0x29), which the default tracking (block-compressed formats only) fills once at first use. With `sparse_plain_all on` they are tracked (log: `sparse-flagged texture serial … in a plain pool … tracked`) and the spray is soft and translucent. A/B on the Nova with Turnip T30, same route and the same frame, contrast between neighbouring pixels in the spray band: off 7.08 (3.8 % dark pixels), on 0.58 (0 %), a frame with no spray 0.33. `DM_VK_SPARSE_PLAIN_ALL=0` turns it off.

- **Online subsystem fallback (cut, not yet seen on this host).** The host refuses the Epic Online Services SDK, so Unreal's default online subsystem is not made, and `LoadDefaultSubsystem` falls back to the subsystem named `NULL`, which this game does not link: the caller then loads through a null pointer at `main+0x14f71dc` (seen about 2.7 s after the start in an earlier port of this game). [`patches.py`](patches.py) (build `e13f632f…`) makes the fallback name `Switch` (Unreal's `FOnlineSubsystemSwitch`, which the game links) with three words at `main+0x1195798`; the original words were checked against the original `main` by disassembly.
