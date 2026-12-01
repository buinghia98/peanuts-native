# Mario + Rabbids Kingdom Battle (`010067300059A000`)

Update 1.9.589692 (v589824) over the supplied base game, SDK 4.4.0, Ubisoft's Snowdrop engine on NVN, with Havok and Wwise. The loaded modules are `main`, `subsdk0` (GLSLC) and `sdk`. The supplied DLC packages are indices 1–4. Brief Mac gameplay testing passed; iOS is unvalidated.

## Memory

- `nninitStartup` sets a 100 MB heap. The NPDM declares 16 MB of system resource, and Snowdrop commits its pages through virtual address memory. The profile keeps the 5 GB guest block, with a 4.375 GB alias region and 256 MB stack region.
- **Resolved: startup null write at `main+0xea25b8`.** [Separate virtual ranges in Snowdrop's page allocator](../../../docs/reference/memory.md#separate-virtual-ranges-in-snowdrops-page-allocator). The allocator constructor (`+0xea217c`) reserves three adjacent 4 GB ranges and does not check reservation failure. The profile's build-gated platform cuts reduce the combined reservation to 3 GB: 2 GB for large allocations, 512 MB for 512 KB pages and 512 MB for 64 KB pages. The constructor's size fields, both combined-size uses and the large allocator's independent maximum page count (`+0xea21f4`, 32768 pages) change together. Its fixed 1 MB large-allocation metadata reserve remains sufficient. The reserve wrapper (`+0xf59fc8`) discards incoming x1/x2, allowing the large-size field override before the call.
- **Resolved: SDK virtual-range overhead.** [The SDK's address-region node area](../../../docs/reference/memory.md#the-sdks-address-region-node-area) and [large-region alignment](../../../docs/reference/memory.md#1-gb-alignment-of-regions-of-1-gb-and-more). SDK build `9de92bad67c4150268943ab4843ace65` has the older VammManager constructor (`sdk+0x93dd8`): a full 1 GB node area, with its limit at `+0x93dfc` and occupied length at `+0x93e8c`. Both become 64 MB; the large-region alignment at `+0x93fe0` becomes 32 MB. These are platform-limit cuts in `sdk_patches.py`.
- **Open:** later pool capacity and the original slab-growth fallbacks need sustained gameplay validation.

## Files and shaders

- The merged RomFS contains 4,004 files, about 2.82 GB, under `moria/sdf` and `moria/sdfconfig`. Shader objects are in Snowdrop's BERG data slices.
- **Resolved: no shaders found.** [Shader records in Snowdrop SDF data slices](../../../docs/reference/shaders.md#shader-records-in-snowdrop-sdf-data-slices). This game uses the zlib record codec; 151 cache records are themselves wrapped in SDF zstd chunks. The section layout matches Sparks of Hope's zstd records. The nested records add 151 stages, including the two fragment programs first missed at the language screen. The controls are 0x838 bytes, and compute code has no code-area header.
- The supplied update and DLC union has 11,625 stages: 10,637 vertex, 734 fragment and 254 compute. Vertex programs use the single-stage cover pairing.
- **Resolved: empty runtime capture stopped packing.** [A GLSL language preamble is not a complete shader](../../../docs/reference/shaders.md#a-glsl-language-preamble-is-not-a-complete-shader). The only `#version` string is a 646-byte header with type macros and no entry point. The initial 30-second run reached its frame loop without calling GLSLC.
- **Resolved: GLSLC rewrite assertion at `subsdk0+0x7340b8`.** [Index copied before the bounds check](../../../docs/reference/rewriter.md#index-copied-before-the-bounds-check). The copy is 71 instructions before the dispatch, across two switches preserving the index and checked register.

## Mac testing

- **Resolved: first-level pipeline compiler abort.** [An unwritten secondary blend source](../../../docs/reference/rendering.md#an-unwritten-secondary-blend-source). Fragment `fd260ce50f4a5625` writes only colour 0, while the draw uses SRC_ALPHA / SRC1_ALPHA for RGB and ZERO / SRC1_ALPHA for alpha. Metal 4's blend specialization crashed in the compiler service; the MTLDevice path reported the missing secondary output. The host folds factors for an absent secondary source to its zero choice. Matching the original GPU's missing-output value remains open in the reference entry.

Game files, logs, saves and binary analysis stay beside the NSPs in `010067300059A000_build` and `010067300059A000-work`. The build script's Mac command supplies the merged RomFS image, all four DLC roots and the shader cache. Use a fresh `DM_CTL` file for each run.

Tested on 2026-10-28 with the registered update, all four DLC images and all 11,625 stamped Mac shader libraries. Language selection, title and campaign menus, File 1 creation, the opening movie, the World 1-1 introduction and pause/resume work. A one-second left-stick movement moved the party along the path and collected two coins. The final run reported no missing shaders or failed pipelines. Testing stopped after this brief exploration check, as requested; battles and sustained play remain untested. Audio was disabled in the final control check.

From a saved File 1, A passes the title, Main Story and file selection. Y skips an already-seen cutscene. Restart Chapter from the pause menu marks the chapter introduction as seen and lets Y skip its replay. Use A for the Ziggy card and Beep-0 dialogue, then the left stick to move the party. The profile's `pso_manifest.tsv` records the menus, introduction and first exploration pipelines.

<!-- PEANUTS begin: Android -->
## Android (Peanuts Native)

### Status

Run on a Retroid Pocket Nova with this host (`dev` plus the host pull requests this profile depends on), Turnip T30, Docked (the launcher's default for this game): language and title menus, a new File 1, the opening movie, the World 1-1 introduction and about 40 minutes of World 1-1 exploration with the left stick and the camera moving, in six runs. The Console mode row switches the running game to Handheld and back (GPU time 7.8 to 4.0 ms at 60 fps). On Qualcomm's own (system) driver the shadows draw as a blocky checker pattern that changes from frame to frame, from the title screen on (see Open on Android).

The launcher shows these settings for this game: Console mode (Handheld or Docked; the profile has no `op_mode` row), Resolution scale, Frame rate cap, and two game options (Game settings › Game; they apply at the next start): **Force maximum internal resolution** and **Disable depth of field**.

- **Force maximum internal resolution (`DM_KB_FULL_RES`, off by default):** the game draws its 3D scene at 5/6 of its window (1066x600 in Handheld, 1600x900 in Docked). It reads that scale, the rodata float32 `0x3f555555` at `main+0x26e8268`, only with `ldr s0,[x8,#0x268]` at `main+0x760b20` (handheld) and `+0x760c74` (docked). With the option on, two `option_patch` words make both loads `fmov s0,#1.0`, so the 3D scene draws at the full window (1280x720 or 1920x1080). The loader checks each word before it writes. On the Retroid Pocket Nova (Docked): the 3D targets go from 1600x900 to 1920x1080 (`selected option code patches: 2 words`), GPU time at 30 fps from 7.6 to 9.1 ms.
- **Disable depth of field (`DM_KB_DOF_OFF`, off by default):** the game's graphics-preset flag byte `main+0x3285585` (stored by the apply callback `main+0xd2af20` as `dof == 0`) is read in one place, `main+0xa55938` `ldrb w8,[x8]`, before `cbnz w8, epilogue` (`main+0xa55944`) in the only caller of the depth-of-field renderer. With the option on, that load becomes `mov w8,#1`, so the game takes its own no-DoF path (as its shipped low preset does) and no depth-of-field pass runs. Off: no word is written. On the Retroid Pocket Nova: the background blur is gone (plants and bushes behind the party are sharp), GPU time 9.1 to 8.8 ms with both options on (`3 words`).
- **`alias_sync on`** ([`dm/games/README.md`](../README.md)): the ambient-occlusion chain of the lit pass packs 4 R8 texels in one RGBA8 texel (a 640x360 R8 and a 160x360 RGBA8 texture over one storage, 640-byte rows). The replay makes one image for each shape, so the lit pass sampled the raw, unblurred occlusion and cliff and brick faces showed dashes with an 8 window-pixel period. With the copy, on the earlier host (Turnip T30), the stripe amplitude at the cliff column went from 4.01 to 0.53 and at the lower cliff face from 2.87 to 0.25, with lighting and frame rate unchanged. On this host (Docked) the log shows `alias sync: on (profile)` and the copies (960x540 R8 and 240x540 RGBA8). The host support for this key is in a separate pull request; until it lands, `dev` ignores the row.
- **`tbuf_store_copy on`:** the sky's compute shaders `38c757aa0b2d5dea` (binding 5) and `6df283f716e87420` (binding 2) store into storage texel buffers 32 bytes off the device's 64-byte alignment; an aligned scratch copy keeps the writes, so the sun colour and the lighting are not lost. On this host the log shows `tbuf store: ... on (profile tbuf_store_copy on ...)`. The host support for this key is in a separate pull request; until it lands, `dev` ignores the row.
- **Frame rate (`game_args -fpslimit 60`, `fps_limit 30`):** the game's maximum frame rate is "no limit" (`FLT_MAX`), which its present code maps to present interval 2: a fixed 30 fps. Its own `-fpslimit N` argument (parsed at `main+0xe8860c`) sets N as the maximum; above 30 it presents at interval 1 and paces itself with its CPU timer, so the host's frame limiter sets the rate. The Frame rate cap offers Game owned, 60, 45, 40, 30 and 20; the default is 30, the game's own rate. Never `-nofpslimit` (interval 0, black 3D in an earlier port). Measured per cap below.

| Cap | Median frame time | Slowest frame time | Game speed |
|---|---|---|---|
| Game owned (60: `-fpslimit 60`) | 16.71 ms | 28.24 ms | 0.998 |
| 60 | 16.70 ms | 39.46 ms | 1.000 (reference) |
| 45 | 22.22 ms | 23.45 ms | 0.998 |
| 40 | 25.00 ms | 26.37 ms | 0.999 |
| 30 (default) | 33.40 ms | 33.85 ms | 0.998 |
| 20 | 50.10 ms | 50.90 ms | 0.994 |

Measured over about 110 s per cap in World 1-1 exploration with the stick and the camera moving (Docked, both options off; GPU time 7.2-7.8 ms at every cap). Game speed is the period of a full camera turn at 60 divided by the period at the cap: the right stick is held for 14 s, the screen is recorded in real time, and the time between returns to the same view is measured (about 0.5 % resolution; the camera is game logic, but other systems are not timed). A game that steps by frame would give 0.75 at 45, 0.67 at 40, 0.50 at 30 and 0.33 at 20. Every cell is 1.00 within 0.6 %. Game owned was measured in its own run (it runs at the 60 pace).

- **Memory peak (RAM use):** 2.17 GiB (`VmHWM` of the game process, 2,275,964 kB; options off); 2.05 GiB with Force maximum internal resolution on.
- **10-minute play log:** 10 min 16 s of World 1-1 exploration with Force maximum internal resolution on at 30 fps: median 33.40 ms, slowest 35.12 ms, GPU 9.1 ms, no hang or crash. The log is attached to the pull request.

- **Memory layout (changed for Android; the rows are not platform-gated; Mac and iOS not re-run):** `patches.py` reserves 4 GB for Snowdrop's allocator (2 GB large allocations, 1 GB per slab class; it was 3 GB with 512 MB per slab class), and `game.tsv` carries `mem_reserve 0x180000000` (6 GB block) and `mem_alias 0x158000000` (5.375 GB). The two rows change together (alias at most the reservation minus 256 MB). Reason: Sparks of Hope, with the same allocator and the same cut shape, aborted in battle loads on the Retroid Pocket Nova when its 64 KB range filled (the slab source loops on `AllocateAddressRegion(4 GB)`, each refusal leaks an SDK node until the node area runs out). The size fields are read back at run time, so a larger slab range needs no other site.

### Tested on

Retroid Pocket Nova: Qualcomm QCS8550 / Adreno 740, 8 GB RAM (7.36 GB visible to Android), Android 13. Driver: Turnip Adreno Driver T30 (Mesa 26.3.0-T30, Vulkan 1.4.359). Qualcomm's own (system) driver: also run on the Nova, all three games (`Qualcomm Technologies Inc. Adreno Vulkan Driver`, build `69e13475cb`, Vulkan 1.3.128), from an empty cache, 3 minutes of World 1-1 exploration. The shadows draw broken on this game (Open on Android). At the default Frame rate cap of 30: median frame time 33.40 ms, slowest 34.63 ms, GPU time 15.8 ms (Turnip T30: 7.6 ms), 29.9 fps; no crash and no GPU hang. Turnip T30 draws the shadows correctly.

### Builds

- `v589824` (1.9.589692): `main=3b39e0c06b8841f1baf0ea4d54286bfe`, `subsdk0=3758eb95355911f578cd54846e006a5a`, `sdk=9de92bad67c4150268943ab4843ace65`. The only build of this profile; the `option_patch` rows name this `main`.

### Open on Android

- Resolution scale: no effect on this game's 3D scene. At 1.5x and at 0.75x the scene's 1920x1080 targets go back to 1x at their first frames (`res scale: x1.50, 5 images scaled 54.7 MiB; passes per frame 3.0 scaled / 50.2 at 1x; scale-downs 4 [pass mix 1, fetch mix 3]`); only small side targets stay scaled, and the picture is the same. The size of the 3D scene comes from Console mode and Force maximum internal resolution.
- Memory: the 6 GB layout is changed for Android (the rows are not platform-gated; Mac and iOS not re-run); battles and later worlds with it are to be checked (only World 1-1 exploration was run).
- Qualcomm's own (system) driver (build `69e13475cb`, Vulkan 1.3.128), on the Nova: shadows draw as a blocky checker pattern of large squares over everything (the castle on the title screen, the grass field, bushes, characters), and the pattern changes from frame to frame. This is not fixed. Turnip T30 draws them correctly. Only on this driver the log has `a SRC1 blend factor with no dual-source module ... the second source reads as zero` (a possible link to the shadows; not verified).
- The `vk_pipelines.keys` files and the logs are attached to the pull request for both drivers, each from an empty cache: `010067300059A000-turnip-T30.vk_pipelines.keys` and `010067300059A000-qualcomm-system.vk_pipelines.keys`.
<!-- PEANUTS end -->

## iOS build

The NSP script produces the unsigned `MarioRabbidsKingdomBattle.ipa` (about 5 GB), with the update, all four supplied DLC images and 14,143 iOS Metal libraries (11,625 stages plus variants). It has not been installed or tested on an iOS device.

## Found on this game

- [An unwritten secondary blend source](../../../docs/reference/rendering.md#an-unwritten-secondary-blend-source).
- [Index copied before the bounds check](../../../docs/reference/rewriter.md#index-copied-before-the-bounds-check).
- [Separate virtual ranges in Snowdrop's page allocator](../../../docs/reference/memory.md#separate-virtual-ranges-in-snowdrops-page-allocator).
- [The SDK's address-region node area](../../../docs/reference/memory.md#the-sdks-address-region-node-area).
- [1 GB alignment of regions of 1 GB and more](../../../docs/reference/memory.md#1-gb-alignment-of-regions-of-1-gb-and-more).
- [Shader records in Snowdrop SDF data slices](../../../docs/reference/shaders.md#shader-records-in-snowdrop-sdf-data-slices).
- [A GLSL language preamble is not a complete shader](../../../docs/reference/shaders.md#a-glsl-language-preamble-is-not-a-complete-shader).

## Open

- Check later battles, the Donkey Kong DLC and sustained memory use.
- iOS testing is performed by the user.
