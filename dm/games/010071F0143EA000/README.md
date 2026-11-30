<!-- PEANUTS: a profile this fork added (Peanuts bring-up of Fire Emblem Warriors: Three Hopes, written from a survey of the game files); upstream has no profile of this game -->
# Fire Emblem Warriors: Three Hopes (`010071F0143EA000`)

Update 1.0.2 (v131072) over the base game v0, with its DLC stub (`010071F0143EB001`). SDK 12.3.7. Koei Tecmo's KTGL engine on **NVN**. Modules `main`, `subsdk0` (the movie library, NintendoSDK_movie: WebM movies) and `sdk`. Controller game.

## Status

Update 1.0.2 boots and plays on a Retroid Pocket Nova with Turnip T30 and R8: the title and its menus, the tutorial and the camp (Chapter 3), and one player's route of about 21 minutes. The title and its menus also run on the system Qualcomm driver. The profile was written from a survey of the game files and a PC shader split, and the game was packed on a Windows PC (`pack_android.py`).

Frame rate, with game speed judged by eye (no clock check): 60 fps in the camp and the tutorial at normal speed; 30 fps at normal speed; 40 fps measured at 39.9 fps (median frame 25.04 ms) in a heavy scene, at normal speed. The run-time keys other than `tbuf_ssbo_copy` are taken from a sibling profile or guessed by rule; none is measured on this game.

TODO (next Nova run): the memory peak (RAM use) and a log of 10 minutes of play past the first scene.

## Tested on

A Retroid Pocket Nova: Qualcomm QCS8550 (Snapdragon 8 Gen 2), Adreno 740, 8 GB RAM, Android 13 (to be checked again in the next device round). Turnip Adreno Driver T30 and R8 (exact versions to be added with that round's log); the system Qualcomm driver for the title menus only. The test app was built from this fork on an earlier upstream base (0.1.8); a run on the current base is still to do.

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
| `tbuf_ssbo_copy on` | `game.tsv` | the light-list fix (below): the light lists are copied on the GPU each frame. Always on, with no setting for the player. Measured on Turnip; the system driver cannot take it |
| `option DM_FEW3H_FULL_RES` and its 66 `option_patch` words | `game.tsv` | the setting "Force maximum internal resolution" (below). Off by default |
| `fps_limit 60`, `fps_modes 20,30,40,45,60` | `game.tsv` | the frame limit list: Game owned, 60, 45, 40, 30 and 20 fps, and 60 (the game's own rate) with nothing stored. 20 and 45 are not run yet (Open) |

Left out on purpose: no `aspect`, `aspect_plan` or `variant` rows (the default 16:9 letterbox applies), no frame-step keys (no `patches.py`, `fps_target` unset), no `op_mode` (the player picks Docked or Handheld), no `readiness.tsv`.

## Force maximum internal resolution

**Current: written and checked against the build's code on a PC; not run on a device yet.**

- **What the game does.** The game renders into a 1920x1080 window in both Docked and Handheld mode, and draws its 3D scene into a part of it at a fixed ratio per scene and mode: 0.75 Docked (1440x810) and 0.6 Handheld (1152x648) in the camp and in battle, read from an 8-entry table in rodata (`main+0x1d9f610`) or, in Handheld, from a constant in code. Co-op uses other ratios (0.75 Docked, 0.5 or 0.59 Handheld), and one menu 0.86. The HUD is drawn at 1920x1080 whatever the ratio. The selector is inlined 33 times in `main`. Each copy first tests a scene index (`main+0x24ea0a0` above 7 gives 0.86), then a "forced full size" bit (`main+0x24ea0a4`, bit 0) that gives 1.0.
- **What the setting does.** The restart option `DM_FEW3H_FULL_RES` writes 66 code words of build `f62a7d41...` before the code is sealed (the shared `option_patch` path; the loader stops the start if a word is not the expected one). In each copy, the load of the forced bit becomes `mov wN, #1` and the branch of the index test becomes a `nop`, so every copy takes the game's own 1.0 path: the 3D scene draws at 1920x1080 in Docked, Handheld and co-op. The table in rodata is not written (an `option_patch` row writes code words only).
- **Checked on the PC.** Each word against the build's code; the byte's only reader in each copy is the bit test; the 0.86 branch and the 1.0 path meet at the same instruction, with no flag or index read in between; no other branch lands on a written word; none of the words is near a word the rewriter changes.
- **Cost.** About 1.8x the 3D pixels of Docked and 2.8x those of Handheld. Not measured.

## Dynamic lights blink between frames

**Current: fixed on Turnip, always on; open on the system driver.** Found on the camp at night (Retroid Pocket Nova, Turnip T30 and R8): the warm glow of lamps, tents and campfires alternated between lit and unlit from one frame to the next while the camera panned; battles use the same lights.

- **Cause.** The clustered light-culling compute shader `afe3b29178c63f21` (23x13x16 groups, local size 64; binding 5, a read-write storage buffer) writes the light lists each frame, and the pixel shaders read them as buffer textures through row-wrap images. The row images came from the CPU's stale bytes, because only texel buffer writes counted as GPU writes. Evidence: skipping that one dispatch (`DM_VK_DISPATCH_SKIP_KEY`) stopped the blinking (0 dropout frames against 20), and no draw-stage shader binds the lists as a storage buffer. `DM_VK_TBUF=0` removes the lights, `DM_VK_WORKER=0` changes nothing.
- **Fix.** The profile key `tbuf_ssbo_copy on` (host switch `DM_VK_TBUF_GW_SSBO`): the lists are copied on the GPU each frame, about 2 copies and 1.67 MB, at most 0.4 ms of GPU time in the camp (the `docs/reference/rendering.md` entry "Buffer textures over storage buffer stores read a stale copy" comes with the host commit that adds `tbuf_ssbo_copy`). The profile key is always on and is not a player setting: the host reads it itself (`vka_draw.c` `TBUF_SSBO_SW`), so no launcher option, recommendation or environment line is involved. `DM_VK_TBUF_GW_SSBO=0` or `1` in the environment (a developer's override: `env.txt`, `env-<title ID>.txt`, Extra environment) wins over the key, and the host logs the value that applies and why at start: `tbuf ssbo: GPU copy of buffer textures over storage buffer stores on (profile tbuf_ssbo_copy on; DM_VK_TBUF_GW_SSBO unset)`. One-frame dropouts of a camp pan: T30 14 to 0, R8 4 to 0. A player confirmed that the camp lights no longer blink (T30).
- **System driver.** Not fixed: the copy needs placed guest memory, which Qualcomm's driver does not give, so the switch declines (`tbuf ssbo ... row image stays`) and the blinking stays. Known issue; use a Turnip driver. Inferred from the code, not run on a device.
- **Open.** The cost in heavy battles (1,000-1,700 draws) is not measured. The `[RED] vk: texture ID ... beyond the table` line once per run after the camp loads is a separate lead, not tied to this.

## Prewarm seed

The profile has no `vk_prewarm.bin`: the maintainer builds the seed, and the key list of this fork's runs is available on request. That list is **695 pipeline keys** (657 vertex, 38 compute; key size 992, key layout `3710792d`, 294,976 bytes), the `vk_pipelines.keys` list of the Nova's own runs, which `dm/tools/vk_prewarm.py seed 010071F0143EA000 <keys>` writes into the profile. Recorded 2026-11-24 on a Retroid Pocket Nova (Turnip T30 for most runs and Turnip R8 for some; the static-input keys below presumably come from system-driver runs), from the boot, the title and its menus, the tutorial, the camp at night, and one player's route of about 21 minutes (76,500 frames, scenes of up to 2,150 draws a frame, two movies). 503 of the vertex keys use vertex input dynamic state (Turnip) and 154 are of the static vertex input path (system driver): a Turnip start drops the 154 at once (`dropped ... another device's keys` in the prewarm line) and keeps them in the list. Recorded by earlier host builds of this fork (the key layout, `vka_gkey`, is unchanged since: the list's layout fingerprint equals the current host's `vka_pw_layout`). Before the seed, a start prepared only the keys of the earlier runs of the device itself (656 to 658 keys, 0.2 s with a warm cache), and a fresh install had none. The effect of the seed on a start is not measured yet. Make it again from runs of the new host after any change to `vka_gkey` (`dm/gfx/vk_android/vka_gkey.h`).

## Fast Prepare

TODO: the profile has no `shader_files.tsv` yet. It needs one full split with `DM_SPLIT_FILES=dm/games/010071F0143EA000/shader_files.tsv`, then a targeted split (`DM_SPLIT_TARGETED=1`) of the same build into a separate output folder, a check that its `shader_map.tsv`, `shader_facts.tsv`, `shader_pairs.tsv` and `pso_pairs.tsv` match the full split's, and both times.

## Open

- **One device only, on an earlier base.** The Nova is the only device it has run on. Everything above that is not a file fact or a measured fact is a guess or a sibling's value: the `mem_used` margin, `tex_flush_upload`, `vconv_range`.
- **Frame rate (TODO for the device round).** 20 and 45 fps are offered and not run. At every cap: the median and slowest frame times and the 10-second game-speed check. So far 60, 30 and 40 were judged by eye, and only 40 has a median.
- **Force maximum internal resolution (TODO for the device round).** Not run: the 3D size with it on (expected 1920x1080 in both modes), the GPU time in the camp and in a heavy battle, and the menu that used 0.86.
- **Resolution scale.** On the earlier base it scaled no image of this game (`0 images scaled`: every 1920x1080 image carries NVN's IMAGE flag, which the scale declines). To be checked again on the current base.
- **Fast Prepare.** No `shader_files.tsv` yet (above).
- **System driver.** Not checked beyond the title menus, and the light-list fix does not apply there (above).
- Which of `main`'s 450 imports have no host hook (`swkbd`, `nfp` amiibo, `ngc` profanity filter, `account`, `aoc`, `HardwareOpus` decoders) has not been checked against the host's hook table.
- The SDK-wide `sdk` rules (node area cut and 2 MiB region alignment) apply to this build (Builds). On the Nova with them in place the game loads a save into the Chapter 3 camp with the usual 3.14 GB heap, no heap-size failure and no address-region call in the log. No battle was run in that check.

## Found on this game

- Buffer textures over storage buffer stores read a stale copy (a `docs/reference/rendering.md` entry that comes with the host commit that adds `tbuf_ssbo_copy`)
