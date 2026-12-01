# Mario + Rabbids Sparks of Hope (`0100317013770000`)

Update 1.6.2225577 (v393216) over the base game, SDK 13.3.5, Ubisoft's Snowdrop engine on NVN, with Havok and Wwise. The ExeFS loads `main` and `sdk`; the seven supplied DLC NSPs are indices 1–7. **Mac: playable opening exploration, including a saved campaign reload. iOS remains unvalidated.**

## Memory

- The NPDM declares 16 MB of system resource. `nninitStartup` (`main+0x4d1300`) sets a 10 MB heap; the engine takes its memory through address regions and commits pages on demand.
- **Resolved: startup reservation failure.** [Separate virtual ranges in Snowdrop's page allocator](../../../docs/reference/memory.md#separate-virtual-ranges-in-snowdrops-page-allocator). The constructor (`main+0x1642b8`) originally gives each pool 4 GB, alongside a 1.1875 MB metadata region. `patches.py` reserves 3 GB with 2 GB for large allocations, 512 MB for 512 KB pages and 512 MB for 64 KB pages. Both uses of the combined size change together (`+0x1642fc`, `+0x164308`); `+0x1642c8` initializes the slab-size fields, and `+0x164300` / `+0x16430c` override the large range. SDK build `43211771ed39e7fcef03d88e27091831` also needs its node area cut to 62 MB (`+0x37c140`, `+0x37c1dc`) and large regions aligned to 32 MB (`+0x37c33c`). With the node cut alone, the 3 GB reservation still fails.
- **Resolved: large allocations crossed the class boundary.** The large allocator's initialization (`main+0x168310`) separately takes a maximum 64 KB page count in `w5`, stored at object `+8`. `patches.py` changes it from 65536 to 32768 (`+0x164338`) to match the 2 GB range. The initial outer-boundary cut alone left this child allocator at its original 4 GB capacity: while loading the first campaign it returned a 12 MB compressed-file buffer exactly at the 512 KB pool's base. `free` routed that pointer to slab handling and interpreted compressed payload as its owner (`main+0x1668dc`). The corrected rewrite loads and reloads the opening campaign. The fixed 1 MB large-allocation metadata reserve (`+0x168308`) still holds more nodes than the reduced capacity needs.
- **Resolved: UI contexts without address space (GitHub issue #483).** Shaking the overalls bush in “An \"Overall\" Nice Day”, or loading a save from the first planet, wrote to `0x78` at `main+0x2c534a8` (`lr=main+0x2c53484`): the 136-byte entry array of a UI node context (`Moria::Services::UI::Shared::Nodes::Context`, built at `main+0x2c4a228`) had no base. Each context reserves 576 KB and 256 KB of address space and never checks the reservation. Measured with a 64 GB alias region (`DM_ALIAS_SIZE=0x1000000000`, `DM_REGIONS`) in the opening quest: the node area (62 MB), a 1.06 GB pool of 4,194,304 272-byte slots (`main+0x94364`), Snowdrop's 3 GB, a 152.6 MB pool of 16-byte entries (`main+0x14dbd4`) and 147 contexts (119.5 MB) end at +4.515 GB, past the profile's 4.375 GB; 150 contexts after the overalls. On the profile's layout the regions reach +4.375 GB, only 110 of the 147 contexts got their 576 KB range, and the overalls bush crashes as in the issue. The 1.06 GB pool had nothing committed: only the memory system's startup (`main+0x94260`) and its teardown (`main+0x94214`) name it or the default-pool slot it fills. `patches.py` gives it 65,536 slots (17 MB, `+0x94354`), which leaves about 1 GB for the contexts and later regions. The same route then picks up the overalls without a crash.
- **Current measurements; later capacity open.** In the reloaded opening quest, 64 KB pages held 291.9 MB active / 296.3 MB of bump space, 512 KB pages held 156 MB / 213.5 MB, and large allocations held 1007.4 MB within a 1280 MB managed span (2048 MB capacity). The shortage flag was zero. The slab allocators (`main+0x164aa8`, `+0x1649a8`) set the game's shortage flag (`+0x169f20`) at their derived ends and retain their original 4 GB reserve fallback. Later worlds and sustained battle play still need capacity testing.

## Files and shaders

- The merged RomFS holds 352 files under `moria/sdf/nx`: Snowdrop `.sdfdata` slices, a `.sdftoc`, a `.sdfver` and a `.mapping`. DLC can supply further slices and shaders.
- **Resolved: no shaders found by the split.** The shaders are compressed records in `BERG` archives: [Shader records in Snowdrop SDF data slices](../../../docs/reference/shaders.md#shader-records-in-snowdrop-sdf-data-slices). The split reads every supplied RomFS, including DLC.
- The registered shader union contains 23,280 stages: 20,400 vertex, 2,599 fragment and 281 compute. Base plus update contributes 18,459; DLC indices 5, 6 and 7 add 632, 2,193 and 1,996 respectively. Indices 1–4 add no unique shaders. Every stage compiles for the Mac, including the pulling and shadow-input variants. A different installed DLC set gets shader tables derived from that set while retaining the registered module fixes.

## Rendering

- **Resolved: compute image writes discarded.** [Image bindings supply shader-write intent](../../../docs/reference/nvn-objects.md#image-bindings-supply-shader-write-intent). The game registers its depth-conversion output through `RegisterTexture` with only `COMPRESSIBLE`; the writable image binding now upgrades its backing before dispatch. The final Mac run uses the real image and renders the lit castle grounds.
- **Current: inactive menu placeholder warnings.** Fragment shaders `184b0b673101a2da`, `4143b4dfc3115f89`, `a5c80eb8e6380096`, `0ca739a46129f292` and `ad34a496c970dff1` declare a 3D texture in slot 3, but some menu draws bind the game's 2D placeholder (texture ID 262). All ten sampling sites are guarded by fragment CB0 float `+0x180` being nonzero or NaN. A capture spanning frames 878–909 found 148 placeholder draws, each with this float exactly zero, and 42 draws with a real 3D texture, each with 150.0. No overlapping deferred uniform updates occurred. The type warning describes an unused binding on this captured route; no shader or binding workaround was added.

## Mac testing

Tested on 2026-10-27 with the registered update and all seven supplied DLC packages. Title and campaign menus, creating File 1, the opening Peach dialogue, walking around the castle grounds, camera movement and collecting coins work. Reloading File 1 returns to the active “An \"Overall\" Nice Day” quest. The final validation uses all 23,280 stamped Mac shader libraries and their generated uniform tables; the earlier image-write failure is gone and no shader libraries are missing on this route.

To drive the Mac test, set `DM_GAME=0100317013770000`, use the rewritten `patched_v393216` modules, the merged update RomFS, the shader output's Mac directory and `DM_AOC_DIR=<build>/aoc`. From a clean boot, `DM_KEYS=40:A,44:A,48:A,52:A` passes the title, campaign menu, File 1 and Continue Journey. Advance the first dialogue with A when starting a new file; use the left stick to walk and the right stick for the camera. Keep `DM_SAVE` in the NSP work folder. Give each boot a fresh `DM_CTL` file so old inputs and diagnostic settings do not replay.

Game files, logs and analysis stay beside the NSPs, in `0100317013770000_build` and `0100317013770000-work`.

<!-- PEANUTS begin: Android -->
## Android (Peanuts Native)

### Status

Run on a Retroid Pocket Nova with this host (`dev` plus the host pull requests this profile depends on), Turnip T30, Docked (the launcher's default for this game): the title, the campaign menu, a saved game ("Continue the journey"), battle previews, battles and about 45 minutes of exploration on the first planet's beach with the left stick and the camera moving. Handheld was also run (an earlier round on this host, and switched live). A first start without a pipeline cache can lose the GPU on Turnip at a battle load; the profile recommends Game settings › Background pipelines Off on Turnip, which avoided it in 7 of 7 cold starts (Open on Android: the cause is not found). On Qualcomm's own (system) driver the ground shadows draw wrong and a cold start crashed once and lost the GPU once in three runs (Open on Android).

The launcher shows these settings for this game: Console mode, Resolution scale, Frame rate cap, and the game option **Force maximum internal resolution** (Game settings › Game; it applies at the next start). Docked is the default (1920x1080 window). The Console mode row switches the running game live (the game answers its controller applet by itself; GPU time 6.3 ms Docked, 4.2 ms Handheld).

- **Force maximum internal resolution (`DM_SOH_FULL_RES`, off by default):** the game draws its 3D scene at a fixed 5/6 of its window. The float 5/6 (`0x3f555555`) is built by `movz w8,#0x5555` / `movk w8,#0x3f55,lsl #16` at `main+0x3366448` / `+0x336644c` (handheld) and `+0x33664a0` / `+0x33664a4` (docked). With the option on, four `option_patch` words make both pairs build 1.0, so the 3D scene draws at the full window (1920x1080 Docked, 1280x720 Handheld). The loader checks each word before it writes. On the Retroid Pocket Nova: Docked 1600x900 to 1920x1080, Handheld 1066x600 to 1280x720 (`selected option code patches: 4 words`); the shade stays lit; GPU time at 30 fps 5.4 to 6.1 ms Handheld (exploration).
- **`alias_sync on`** ([`dm/games/README.md`](../README.md)): the ambient chain of the lit shaders packs 4 R8 texels in one RGBA8 texel (640x360 R8 and 160x360 RGBA8, one storage, 640-byte rows). The replay makes one image for each shape, so the R8 occlusion input read 0 and shade drew near-black on the Retroid Pocket Nova (Turnip T30); with the copy, near-black in the shade band went from 48-78 % to 0.0-0.1 % and the frame rate did not change. On this host the log shows `alias sync: on (profile)` and one copy line a run (`640x360 VkFormat 9` into `160x360 VkFormat 37`), and the shade is lit. The host support for this key is in a separate pull request; until it lands, `dev` ignores the row.
- **`tbuf_store_copy on`:** compute stores into storage texel buffers at an offset the device cannot view (the `[RED]` unaligned texel buffer lines, offset 0xff20, alignment 64) go through an aligned scratch copy. On the earlier host: 0 refused copies and 0 `[RED]` lines in a save, a new game and a battle. On this host the log shows `tbuf store: ... on (profile tbuf_store_copy on ...)`. The host support for this key is in a separate pull request; until it lands, `dev` ignores the row.
- **Frame rate (`game_args -fpslimit 60`, `fps_limit 30`):** the game limits itself to 30 fps (present interval 2). `-fpslimit 60` is the game's own command-line argument (parsed at `main+0x281e14..0x281e90`): with it the game presents at interval 1 and its clock runs at 1/60 s, so the host's frame limiter sets the rate. The Frame rate cap offers Game owned, 60, 45, 40, 30 and 20; the default is 30, the game's own rate. Never `-nofpslimit` (black 3D in an earlier port). Measured per cap below.

Docked (the default), Force maximum internal resolution off, the first planet's beach, about 110 s per cap with the stick and the camera moving:

| Cap | Median frame time | Slowest frame time | Game speed |
|---|---|---|---|
| Game owned (60: `-fpslimit 60`) | 16.68 ms | 36.98 ms | 1.000 |
| 60 | 16.70 ms | 42.64 ms | 1.000 (reference) |
| 45 | 22.22 ms | 25.76 ms | 1.002 |
| 40 | 25.00 ms | 26.00 ms | 1.000 |
| 30 (default) | 33.40 ms | 33.83 ms | 0.999 |
| 20 | 50.10 ms | 51.13 ms | 0.998 |

GPU time 7.3-8.6 ms at every cap. With the option on: 33.40 ms median / 33.93 ms slowest at 30 and 16.70 / 36.69 ms at 60 (GPU 8.4 and 8.9 ms). Game speed is the period of a full camera turn at 60 divided by the period at the cap: the right stick is held for 14 s, the screen is recorded in real time, and the time between returns to the same view is measured (beach exploration, about 0.5 % resolution; the camera is game logic, but other systems are not timed). A game that steps by frame would give 0.75 at 45, 0.67 at 40, 0.50 at 30 and 0.33 at 20. Every cell is 1.00 within 0.2 %. Game owned was measured in its own run (it runs at the 60 pace).

Handheld (an earlier round on this host), option off, about 110 s per cap (exploration; Game owned in the battle-preview scene):

| Cap | Median frame time | Slowest frame time | Game speed |
|---|---|---|---|
| Game owned (60: `-fpslimit 60`) | 16.68 ms | 34.56 ms | 0.999 |
| 60 | 16.70 ms | 30.37 ms | 1.000 (reference) |
| 45 | 22.22 ms | 42.96 ms | 1.000 |
| 40 | 25.00 ms | 42.70 ms | 1.001 |
| 30 (default) | 33.40 ms | 33.87 ms | 0.999 |
| 20 | 50.09 ms | 51.97 ms | 1.001 |

GPU time 4.6-5.4 ms. Game speed is measured the same way as in Docked (camera turn period, beach exploration; Game owned in its own run). Every cell is 1.00 within 0.2 %.

- **Memory peak (RAM use):** 2.34 GiB (`VmHWM` of the game process, 2,455,744 kB; Handheld, option on, a 24-minute run); Docked 2.31 GiB (2,418,388 kB, option off).
- **10-minute play log:** 10 min 19 s of exploration (Handheld, option on, 30 fps): median 33.40 ms, slowest 45.88 ms, GPU 6.1 ms; the same run's 24 minutes had no hang or crash. The log is attached to the pull request.
- **Coins in Docked mode:** gold on Turnip T30 (the wrong colours of GitHub issue #483 were not seen).

- **Memory layout (changed for Android; the rows are not platform-gated; Mac and iOS not re-run):** `patches.py` cuts Snowdrop's ranges to 4 GB in total (2 GB large allocations, 1 GB for 512 KB pages, 1 GB for 64 KB pages; `+0x1642c8` 1 GB, `+0x1642fc` and `+0x164308` 4 GB), and `game.tsv` carries `mem_reserve 0x180000000` (6 GB block) and `mem_alias 0x158000000` (5.375 GB). Both memory rows change together: `mem_init_once` needs the alias to be at most the reservation minus 256 MB. Reason: on the Retroid Pocket Nova two battle loads aborted (`nn::diag` at `sdk+0x16ba48`) after the 512 MB 64 KB range filled; the slab source then asks `AllocateAddressRegion(4 GB)` in a loop that cannot succeed in the alias region, each refusal leaks an SDK node and the 62 MB node area runs out. The size fields, the free path and the one size getter (`+0x166da0`) derive their values at run time. On this host: 3 battle starts and 2 battles played to their end, with no battle-load abort.

### Tested on

Retroid Pocket Nova: Qualcomm QCS8550 / Adreno 740, 8 GB RAM (7.36 GB visible to Android), Android 13. Driver: Turnip Adreno Driver T30 (Mesa 26.3.0-T30, Vulkan 1.4.359). Qualcomm's own (system) driver: also run on the Nova, all three games (`Qualcomm Technologies Inc. Adreno Vulkan Driver`, build `69e13475cb`, Vulkan 1.3.128). On this game the ground shadow patches move between frames (Open on Android). At the default Frame rate cap of 30, Docked, on Beacon Beach: median frame time 33.40 ms, slowest 33.83 ms, GPU time 14.3 ms (Turnip T30: 8.6 ms), 29.9 fps. Turnip T30 draws the shadows correctly.

### Builds

- `v393216` (1.6.2225577): `main=5b76a43b231e0640521ac66203f7c178`, `sdk=43211771ed39e7fcef03d88e27091831`. The only build of this profile; the `option_patch` rows name this `main`.

### Open on Android

- **First start without a pipeline cache (no prewarm seed): the GPU can be lost at a battle load on Turnip T30.** With an empty cache, a battle load lost the GPU (`GPU hang: vkWaitSemaphores -4 (the device is lost)`, a 120-240-draw submission): 21 s after "Continue the journey" from a save that starts in a battle preview (Handheld and Docked), and once at a first world-to-battle load. Loading straight into exploration did not hang (2 runs). A run with the cache that a hung run left goes on, so the next start works. The run counts are in the next bullet. The attached `vk_pipelines.keys` (from an empty cache: exploration, battle preview, battles, menus) is for the seed; a seed covers only the recorded pipelines. The driver-side cause is not known.
- **Recommendation: Background pipelines off on Turnip (`recommend driver.id=18 pso_async=off`). The cause of the hang is still not found.** Measured on Turnip T30 with the final build (Docked, the battle-preview save, an empty cache before each run, 170 s watched after "Continue the journey"). With Background pipelines on (the default before this profile): 5 of 5 cold starts from the battle-preview save lost the GPU on the final build (2 on 2026-12-01, plus 3 earlier runs on the same host and scene); other host switches (`DM_VK_GPL=0`, `TU_DEBUG=nolrz`, `DM_VK_XP_TS=4`) did not help. With Background pipelines off (`DM_VK_PSO_ASYNC=0`): 7 of 7 cold starts loaded. The row only sets the recommended value: the player's own choice in Game settings wins, and the row shows it as recommended. Cost, on a cold first run only: 64 pipelines on the frame path, 0.90-0.99 s of single-frame waits in total, the longest 120-130 ms; later runs use the cache. With a warm cache there is no difference (median / slowest frame 33.40 / 33.84 ms with it on, 33.40 / 33.92 ms off; GPU 6.9 ms both). With Background pipelines on, the hang is still open. Not tried: `DM_VK_UPLOAD_BATCH=0`.
- Resolution scale: no effect on this game's 3D scene. Handheld at 1.5x and at 0.75x: `0 images scaled; passes per frame 0.0 scaled / 51.7 at 1x; scale-downs 8 [pass mix 2, fetch mix 6]` (the G-buffer fetch keeps the lit targets at 1x), GPU time 5.5 ms at both. Not tried Docked. The size of the 3D scene comes from Console mode and Force maximum internal resolution.
- Battles were played on the first planet only (no battle won); later worlds are not run. Whether 1 GB for the 64 KB range is enough later is not known.
- The 10-minute log is a Handheld run; Docked runs were shorter (about 110 s per cap and 3-minute cold runs).
- Issue #483's wrong coin colours in Docked: not seen on Turnip T30 (Status); no coin-colour result on Qualcomm's own driver.
- Qualcomm's own (system) driver (build `69e13475cb`, Vulkan 1.3.128), on the Nova: the dark ground shadow patches move between frames 0.3 s apart (crates, rocks), objects have no stable ground shadow, and the title background shows white square blocks. This is not fixed. Turnip T30 draws them correctly. Only on this driver the log has `a SRC1 blend factor with no dual-source module ... the second source reads as zero` (a possible link to the shadows; not verified).
- Qualcomm's own driver, cold start (empty cache, battle-preview save): run 1 crashed (SIGSEGV in Qualcomm's shader compiler, `libllvm-qgl.so`, during background pipeline creation, 5 s after the first frames); run 2 (cache from run 1) lost the GPU at the battle-preview load (`GPU hang: no progress; fence 25434 not reached in 6.1 s`); run 3 (cache from runs 1-2) played. The recommendation above is for Turnip only; Background pipelines off was not tested on this driver.
- The `vk_pipelines.keys` files, the logs and the hang logs are attached to the pull request for both drivers: `0100317013770000-turnip-T30.vk_pipelines.keys` (from an empty cache) and `0100317013770000-qualcomm-system.vk_pipelines.keys` (from run 3 above, which started on the cache of runs 1 and 2).
<!-- PEANUTS end -->

## iOS build

The NSP script produced `MarioRabbidsSparksOfHope.ipa` (9.8 GB) on 2026-10-27, containing the registered update, all seven DLC packages and 23,280 iOS shader libraries. The app is unsigned, for the user to sideload. It has not been installed or tested on an iOS device.

## Found on this game

- [Image bindings supply shader-write intent](../../../docs/reference/nvn-objects.md#image-bindings-supply-shader-write-intent): compute writes to render textures used as images, even when their builder omitted `IMAGE`.
- [oe calls answered without an applet proxy](../../../docs/reference/services.md#oe-calls-answered-without-an-applet-proxy): `EnableAlbumImageTakenNotification` reaches the am proxy the host does not create. The host now handles it alongside the disable call.
- [Shader records in Snowdrop SDF data slices](../../../docs/reference/shaders.md#shader-records-in-snowdrop-sdf-data-slices).
- [Separate virtual ranges in Snowdrop's page allocator](../../../docs/reference/memory.md#separate-virtual-ranges-in-snowdrops-page-allocator).

## Open

- Play into a battle, check later rendering and measure memory over sustained play; the initial exploration test does not establish whole-game compatibility.
- Docked mode: coins are reported with wrong colours (GitHub issue #483; correct in handheld). Not investigated.
- iOS testing is performed by the user.
