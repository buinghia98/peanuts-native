<!-- PEANUTS: a profile this fork added (Peanuts bring-up of Fire Emblem Warriors: Three Hopes, written from a survey of the game files); upstream has no profile of this game -->
# Fire Emblem Warriors: Three Hopes (`010071F0143EA000`)

Update 1.0.2 (v131072) over the base game v0, with its DLC stub (`010071F0143EB001`). SDK 12.3.7. Koei Tecmo's KTGL engine on **NVN**. Modules `main`, `subsdk0` (the movie library, NintendoSDK_movie: WebM movies) and `sdk`. Controller game.

## Status

Update 1.0.2 boots and plays on a Retroid Pocket Nova with this host (`dev`), Turnip T30, Docked (the default: the profile has no `op_mode`): the title and its menus, a new game, the opening movie, the prologue dialogue, the tutorial field at night and the Chapter 3 camp at night (from a save). Earlier runs on an older Peanuts host (0.1.8 base) also covered one player's route of about 21 minutes, Turnip R8. On Qualcomm's own (system) driver the character's shadow is missing or detached and the camp runs at about 34 fps under the cap of 60 (Open). The profile was written from a survey of the game files and a PC shader split, and the game was packed on a Windows PC (`pack_android.py`).

Frame rate on the Retroid Pocket Nova, Docked, the tutorial field at night with the left stick and the camera moving, about 110 s per cap:

| Cap | Median frame time | Slowest frame time | Game speed |
|---|---|---|---|
| Game owned (60) | 16.72 ms | 63.79 ms | 1.002 |
| 60 (default) | 16.70 ms | 57.90 ms | 1.000 (reference) |
| 45 | 22.22 ms | 23.64 ms | 1.001 |
| 40 | 25.00 ms | 47.21 ms | 0.999 |
| 30 | 33.40 ms | 33.98 ms | 1.001 |
| 20 | 50.10 ms | 51.03 ms | 1.001 |

Game owned was measured with Force maximum internal resolution on, the other caps with it off (GPU time 6.2-6.3 ms off, 8.2 ms on).

Game speed is the period of a full camera turn at 60 divided by the period at the cap: the right stick is held for 14 s, the screen is recorded in real time, and the time between returns to the same view is measured (about 0.5 % resolution; the camera is game logic, but other systems are not timed). A game that steps by frame would give 0.75 at 45, 0.67 at 40, 0.50 at 30 and 0.33 at 20. Measured in the tutorial field at night; every cell is 1.00 within 0.2 % (the two clips at 60 agree within 0.2 %).

- **Memory peak (RAM use):** 2.61 GiB (`VmHWM` of the game process, 2,733,612 kB; Force maximum internal resolution on); 2.57 GiB (2,696,896 kB) with it off.
- **10-minute play log:** 10 min 18 s of the tutorial field with Force maximum internal resolution on at 60 fps: median 16.69 ms, slowest 63.79 ms, GPU 8.0 ms, no hang or crash. The log is attached to the pull request.
- **Console mode:** Docked by default; the Console mode row switches the running game to Handheld and back (GPU time 6.4 to 4.7 ms).

The run-time keys other than `sb_gw` are taken from a sibling profile or guessed by rule; none is measured on this game.

## Tested on

Retroid Pocket Nova: Qualcomm QCS8550 / Adreno 740, 8 GB RAM (7.36 GB visible to Android), Android 13. Driver: Turnip Adreno Driver T30 (Mesa 26.3.0-T30, Vulkan 1.4.359). Qualcomm's own (system) driver: also run on the Nova, all three games (`Qualcomm Technologies Inc. Adreno Vulkan Driver`, build `69e13475cb`, Vulkan 1.3.128), from an empty cache: the Chapter 3 camp at night (from a save), about 3 minutes with the stick and the camera moving, at the Frame rate cap of 60. The shadows draw broken on this game (Open). Median frame time 29.05 ms, slowest 84.33 ms, GPU time 27.5 ms (Turnip T30, same camp: 7.7 ms), 34.3 fps: the cap of 60 is not held. No crash and no GPU hang. Turnip T30 draws the shadows correctly.

## Builds

- **Builds.** `main` `f62a7d41caac7d6d22d5e1384cee3720`, `subsdk0` `bffed55ea46c1b48ddeabcacdfbf81bf` (the movie library), `sdk` `56ec24747ec9e7f19b3efb062483a19d`. `sdk` and `subsdk0` are byte-identical to Fire Emblem Engage's builds ([0100A6301214E000](../0100A6301214E000/README.md)): the `sdk` build has no row of its own in `dm/tools/sdk_patches.py`, so it takes the SDK-wide function rules, as Engage's does. Five instructions are patched, found by matching the function bodies: the two of the AddressRegionManager node area (1 GB to 62 MB) and the three size-class alignments of `AllocateAddressRegion` (regions of 4 MiB and up aligned to 2 MiB). They are written for virtual-address-memory games and this game has none (below), so they are expected to be harmless; keep them in mind if the heap or alias mappings behave oddly.
- **NPDM.** 64-bit, 39-bit address space, main thread priority 44, main stack 1 MB, **system resource size 0** (no virtual address memory: the game sizes its heap with `SetHeapSize`), 47 services.
- **Graphics.** `main` imports `nvnBootstrapLoader` and no other `nvn` symbol, no EGL or Vulkan. No `glslcCompile` import and no GLSLC module: nothing is compiled at run time, so no run-time capture is needed for the shader library.
- **RomFS** (1,770 files, 13.36 GB, the update as one standalone package). The newer RDB, the form of ROMANCE OF THE THREE KINGDOMS 8 REMAKE ([0100C2A01A730000](../0100C2A01A730000/README.md)): `File/CMN/Asset/FDataPackage/Master/root.rdb` and `system.rdb` (`_DRK0000` indexes with a `.rdx` each) over 1,417 `0x<KTID>.fdata` files (`PDRK0000` header, then `IDRK0000` entries; 7.7 GB, the largest 1.6 GB) and 28 `Master/data/*.file` (2.6 GB); 300 loose `.webm` movies (3.0 GB, `File/REGION/WW/Movie/`). `LinkData/` (the older LINKDATA form of Fire Emblem: Three Houses, about 0.07 GB, per-language files under `LANG/`) holds no shaders.
- **Shaders.** `shader_split.py` reads this layout as it is, with no new reader: **63,902 shaders** (pixel 58,808, vertex 4,794, compute 298, geometry 2), 63,767 of them in G2S containers inside the `.fdata` entries and 135 as GLSLC outputs in `main`. The vertex shaders are single-stage programs, paired with a cover of one pixel shader (`shader_pairs.tsv`, 4,794 pairs). `shader_facts.tsv` has the 298 compute answers. The packages are named `<stage>_file.bin` and `<stage>_main.bin` (`shader_groups /File/=file /LinkData/=linkdata`: every shader came from the `/File/` group).
- **DLC.** The 124 KB DLC NSP holds one 312-byte RomFS file (`SUXXORS`): effectively a licence stub. `main` imports `nn::aoc::CountAddOnContent` and `ListAddOnContent`, so the host should report one add-on index.

## What it needs

| Setting | Where | Why |
|---|---|---|
| 4 GB layout: `mem_reserve 0x100000000`, `mem_alias 0x10000000`, `mem_stack 0x10000000`, `app_pool 0xCD500000`, `sys_resource 0x0` | [`game.tsv`](game.tsv) | the NPDM declares no system resource; the survey's guess, equal to Age of Calamity and Romance of the Three Kingdoms 8 Remake. The heap check that would measure it does not run on a PC |
| no `mem_used` (default 64 MB) | `game.tsv` | the rewritten modules are 59.4 MiB (main 38.5, sdk 13.8, subsdk0 7.1) plus about 2.4 MB of bss: the default clears them by only about 2 MB. If the host log shows `SetHeapSize` failing against the used memory size, set `mem_used` to the modules' size rounded up to 2 MB plus 4 MB (about `0x4400000`) |
| `tex_flush_upload on` | `game.tsv` | taken over from Age of Calamity (movie frames copied into a CPU-visible pool and published with `nvnMemoryPoolFlushMappedRange`; without the upload its movie stayed black). The movie library is the same, not seen on this game yet |
| `vconv_range on` | `game.tsv` | taken over from Age of Calamity (KTGL's Half2 / Short2 attributes feed integer shader inputs; converting them on the CPU over the whole bound range cost millions of vertices a frame). Not measured here |
| `sb_gw on` | `game.tsv` | the light-list fix (below), `dev`'s key: the light lists are read through a copy the GPU makes. Always on, with no setting for the player. Measured on Turnip |
| `option DM_FEW3H_FULL_RES` and its 66 `option_patch` words | `game.tsv` | the setting "Force maximum internal resolution" (below). Off by default |
| `fps_limit 60`, `fps_modes 20,30,40,45,60` | `game.tsv` | the frame limit list: Game owned, 60, 45, 40, 30 and 20 fps, and 60 (the game's own rate) with nothing stored. Every cap is measured (Status) |

Left out on purpose: no `aspect`, `aspect_plan` or `variant` rows (the default 16:9 letterbox applies), no frame-step keys (no `patches.py`, `fps_target` unset), no `op_mode` (the player picks Docked or Handheld), no `readiness.tsv`.

## Force maximum internal resolution

**Current: run on the Retroid Pocket Nova (Docked, tutorial field): `selected option code patches: 66 words`, the ground and grass visibly sharper, GPU time at 60 fps from 6.3 to 8.2 ms. Co-op and the 0.86 menu not reached.**

- **What the game does.** The game renders into a 1920x1080 window in both Docked and Handheld mode, and draws its 3D scene into a part of it at a fixed ratio per scene and mode: 0.75 Docked (1440x810) and 0.6 Handheld (1152x648) in the camp and in battle, read from an 8-entry table in rodata (`main+0x1d9f610`) or, in Handheld, from a constant in code. Co-op uses other ratios (0.75 Docked, 0.5 or 0.59 Handheld), and one menu 0.86. The HUD is drawn at 1920x1080 whatever the ratio. The selector is inlined 33 times in `main`. Each copy first tests a scene index (`main+0x24ea0a0` above 7 gives 0.86), then a "forced full size" bit (`main+0x24ea0a4`, bit 0) that gives 1.0.
- **What the setting does.** The restart option `DM_FEW3H_FULL_RES` writes 66 code words of build `f62a7d41...` before the code is sealed (the shared `option_patch` path; the loader stops the start if a word is not the expected one). In each copy, the load of the forced bit becomes `mov wN, #1` and the branch of the index test becomes a `nop`, so every copy takes the game's own 1.0 path: the 3D scene draws at 1920x1080 in Docked, Handheld and co-op. The table in rodata is not written (an `option_patch` row writes code words only).
- **Checked on the PC.** Each word against the build's code; the byte's only reader in each copy is the bit test; the 0.86 branch and the 1.0 path meet at the same instruction, with no flag or index read in between; no other branch lands on a written word; none of the words is near a word the rewriter changes.
- **Cost.** About 1.8x the 3D pixels of Docked and 2.8x those of Handheld. Measured Docked in the tutorial field at 60 fps: GPU time 6.3 ms off, 8.2 ms on.

## Dynamic lights blink between frames

**Current: fixed with `dev`'s key `sb_gw on`, always on.** Found on the camp at night (Retroid Pocket Nova, Turnip T30 and R8): the warm glow of lamps, tents and campfires alternated between lit and unlit from one frame to the next while the camera panned; battles use the same light culling, but were not measured.

- **Cause.** The clustered light-culling compute shader `afe3b29178c63f21` (23x13x16 groups, local size 64; binding 5, a read-write storage buffer bound with a size) writes the light lists each frame, and the pixel shaders read them as buffer textures through row-wrap images. The row images came from the CPU's stale bytes, because only texel buffer writes counted as GPU writes. Evidence: skipping that one dispatch (`DM_VK_DISPATCH_SKIP_KEY`) stopped the blinking (0 dropout frames against 20), and no draw-stage shader binds the lists as a storage buffer. `DM_VK_TBUF=0` removes the lights, `DM_VK_WORKER=0` changes nothing.
- **Fix.** The light culling uses `dev`'s profile key `sb_gw on` ([Buffer textures over a storage buffer the GPU writes](../../../docs/reference/rendering.md#buffer-textures-over-a-storage-buffer-the-gpu-writes-android); Hyrule Warriors: Age of Calamity has the same light culling and the same key): the stores of a storage buffer bound with a size count as pending GPU writes, so the lit draws read the lists through a copy the GPU makes. No host change and no player setting. `DM_VK_SB_GW=0` or `1` (a developer's override) wins over the key.
- **Measured.** Retroid Pocket Nova, Turnip T30, the Chapter 3 camp at night next to a lit brazier and tents, 20-second clips while the camera pans, one-frame light dropouts counted per clip (a frame whose warm-pixel count is below 60 % of both neighbours): `sb_gw` off 26 dropouts; `sb_gw` on 0 and 0 (two clips). With `sb_gw` on: about 2 buffer textures (1.7 MB) copied on the GPU each frame, and GPU time 7.65-7.67 ms against 7.60 ms with `sb_gw` off. The log shows `tbuf gw: texture ID ... (1665280 bytes) ... through a copy the GPU makes`.
- **System driver.** On Qualcomm's own driver the character's shadow draws broken (Open). This fix was not checked on its own there.
- **Open.** Battles under `sb_gw` and its cost over the whole game are not measured (only the camp). The `[RED] vk: texture ID ... beyond the table` line once per run after the camp loads is a separate lead, not tied to this.

## Prewarm seed

The profile has no `vk_prewarm.bin`: the maintainer builds the seed. The `vk_pipelines.keys` of a Turnip T30 run on this host, from an empty pipeline cache (the title, a new game, the opening movie, the prologue dialogue, the tutorial field and every cap), is attached to the pull request as `010071F0143EA000-turnip-T30.vk_pipelines.keys`. A second keys file from Qualcomm's own (system) driver, also from an empty cache (the Chapter 3 camp at night), is attached as `010071F0143EA000-qualcomm-system.vk_pipelines.keys`. The first run from the empty cache did not hang, on either driver.

## Fast Prepare

[`shader_files.tsv`](shader_files.tsv) names the 2 of 1,770 RomFS files that hold shaders (`File/CMN/Asset/FDataPackage/Master/0x38f972af.fdata`, `0x52482d03.fdata`). On a Windows PC, a full split of 1.0.2 with `DM_SPLIT_FILES` took 47.9 s (all 1,770 files read, 63,902 shaders) and a targeted split (`DM_SPLIT_TARGETED=1`) of the same build into a separate folder took 48.5 s (2 files read; it logged `targeted split: its tables are the profile's, byte for byte`). Its `shader_map.tsv`, `shader_facts.tsv`, `shader_pairs.tsv` and `pso_pairs.tsv` are the same as the full split's and the profile's (same SHA-256). The times are alike because these two files hold almost all of the data.

## Open

- **One device only.** The Nova is the only device it has run on. Everything above that is not a file fact or a measured fact is a guess or a sibling's value: the `mem_used` margin, `tex_flush_upload`, `vconv_range`.
- **Force maximum internal resolution:** co-op, the 0.86 menu and heavy battles not run.
- **Resolution scale.** No effect in the title (`0 images scaled`, no scale-up at 1.5x or 0.75x); gameplay with it not run.
- **Light-list fix (`sb_gw`):** measured in the camp only; battles not measured.
- **System driver** (build `69e13475cb`, Vulkan 1.3.128). On the Nova, the character's shadow is missing in most frames and shows in others as a detached green or teal shape. The camp runs at about 34 fps (median 29.05 ms, slowest 84.33 ms, GPU 27.5 ms), so the cap of 60 is not held. This is not fixed. Turnip T30 draws the shadows correctly. Only on this driver the log has `a SRC1 blend factor with no dual-source module ... the second source reads as zero` (a possible link to the shadows; not verified).
- Which of `main`'s 450 imports have no host hook (`swkbd`, `nfp` amiibo, `ngc` profanity filter, `account`, `aoc`, `HardwareOpus` decoders) has not been checked against the host's hook table.
- The SDK-wide `sdk` rules (node area cut and 2 MiB region alignment) apply to this build (Builds). On the Nova with them in place the game loads a save into the Chapter 3 camp with the usual 3.14 GB heap, no heap-size failure and no address-region call in the log. No battle was run in that check.

## Found on this game

- [Buffer textures over a storage buffer the GPU writes](../../../docs/reference/rendering.md#buffer-textures-over-a-storage-buffer-the-gpu-writes-android): the clustered light lists (`dev`'s entry; this game takes the same key).
