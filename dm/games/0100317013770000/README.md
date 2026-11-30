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

**Not yet run on a device with this host (`dev`); to re-check on device.** Earlier runs on the Retroid Pocket Nova used an older Peanuts host (0.1.8 base) with the same keys: boot, the opening exploration, battle entries and normal play, with the shade lit and no battle-load abort. Nothing below is measured on `dev` yet.

The launcher shows these settings for this game: Console mode (locked to Handheld by `op_mode handheld`), Resolution scale, Frame rate cap, and the game option **Force maximum internal resolution** (Game settings › Game; it applies at the next start).

- **`op_mode handheld`:** the Retroid Pocket Nova is a handheld. Docked, the coins draw with wrong colours (GitHub issue #483, correct in handheld). `DM_OPMODE=1` is the docked A/B.
- **Force maximum internal resolution (`DM_SOH_FULL_RES`, off by default):** the game draws its 3D scene at a fixed 5/6 of its window. The float 5/6 (`0x3f555555`) is built by `movz w8,#0x5555` / `movk w8,#0x3f55,lsl #16` at `main+0x3366448` / `+0x336644c` (handheld) and `+0x33664a0` / `+0x33664a4` (docked). With the option on, four `option_patch` words make both pairs build 1.0, so the 3D scene draws at the full window (1280x720 in Handheld). The loader checks each word before it writes. On the earlier host the handheld pair gave a 1280x720 3D scene, the shade stayed lit and the GPU time went up by about 0.5 ms.
- **`alias_sync on`** ([`dm/games/README.md`](../README.md)): the ambient chain of the lit shaders packs 4 R8 texels in one RGBA8 texel (640x360 R8 and 160x360 RGBA8, one storage, 640-byte rows). The replay makes one image for each shape, so the R8 occlusion input read 0 and shade drew near-black on the Retroid Pocket Nova (Turnip T30); with the copy, near-black in the shade band went from 48-78 % to 0.0-0.1 % and the frame rate did not change. The host support for this key is in a separate pull request; until it lands, `dev` ignores the row.
- **`tbuf_store_copy on`:** compute stores into storage texel buffers at an offset the device cannot view (the `[RED]` unaligned texel buffer lines, offset 0xff20, alignment 64) go through an aligned scratch copy. On the earlier host: 0 refused copies and 0 `[RED]` lines in a save, a new game and a battle. The host support for this key is in a separate pull request; until it lands, `dev` ignores the row.
- **Frame rate (`game_args -fpslimit 60`, `fps_limit 30`):** the game limits itself to 30 fps (present interval 2). `-fpslimit 60` is the game's own command-line argument (parsed at `main+0x281e14..0x281e90`): with it the game presents at interval 1 and its clock runs at 1/60 s, so the host's frame limiter sets the rate. The Frame rate cap offers Game owned, 60, 45, 40, 30 and 20; the default is 30, the game's own rate. Never `-nofpslimit` (black 3D in an earlier port). On the earlier host, 30 ran with even 33.4 ms intervals and 60 ran at 59.8-60.0 fps with the same walk end position (game speed equal).

| Cap | Median frame time | Slowest frame time | Game speed |
|---|---|---|---|
| Game owned | TODO (device round) | TODO | TODO |
| 60 | TODO (device round) | TODO | TODO |
| 45 | TODO (device round) | TODO | TODO |
| 40 | TODO (device round) | TODO | TODO |
| 30 (default) | TODO (device round) | TODO | TODO |
| 20 | TODO (device round) | TODO | TODO |

- **Memory peak (RAM use):** TODO (device round).
- **10-minute play log:** TODO (device round; a log of at least 10 minutes of play from the Retroid Pocket Nova run).

- **Memory layout (Android only):** `patches.py` cuts Snowdrop's ranges to 4 GB in total (2 GB large allocations, 1 GB for 512 KB pages, 1 GB for 64 KB pages; `+0x1642c8` 1 GB, `+0x1642fc` and `+0x164308` 4 GB), and `game.tsv` carries `mem_reserve 0x180000000` (6 GB block) and `mem_alias 0x158000000` (5.375 GB). Both memory rows change together: `mem_init_once` needs the alias to be at most the reservation minus 256 MB. Reason: on the Retroid Pocket Nova two battle loads aborted (`nn::diag` at `sdk+0x16ba48`) after the 512 MB 64 KB range filled; the slab source then asks `AllocateAddressRegion(4 GB)` in a loop that cannot succeed in the alias region, each refusal leaks an SDK node and the 62 MB node area runs out. The size fields, the free path and the one size getter (`+0x166da0`) derive their values at run time. On the earlier host: boot, battle entries and normal play with no battle-load abort. **iOS:** a single reservation is capped at 6 GB and 5 GB is the most proven on a phone, so this layout is not meant for iOS (the Mac/iOS values were 5 GB / 4.375 GB with the 3 GB cut).

### Tested on

Retroid Pocket Nova: Qualcomm QCS8550 / Adreno 740, 8 GB RAM, Android 13, Turnip T30. **To re-check on device** with this host.

### Builds

- `v393216` (1.6.2225577): `main=5b76a43b231e0640521ac66203f7c178`, `sdk=43211771ed39e7fcef03d88e27091831`. The only build of this profile; the `option_patch` rows name this `main`.

### Open on Android

- Frame times and game speed per cap (table above): not measured on `dev`. Until they are, every cap is unmeasured.
- Resolution scale: its effect on this game is to be measured. On the earlier host `DM_RES_SCALE=1.5` did nothing (the G-buffer fetch keeps the lit G-buffers at 1x).
- Force maximum internal resolution on `dev`: the 3D size, the GPU time and the shade at 1280x720. The docked pair is not run on a device.
- Docked: the coin colours (#483) and the 1920x1080 window; `op_mode handheld` stays until a docked run is clean.
- Memory: the 6 GB layout is Android only; whether 1 GB for the 64 KB range is enough for later worlds is not known. Later worlds are not run on any platform.
- The pipeline keys (`vk_pipelines.keys`) per driver from a fresh cache, and a log (Settings › Share log).
- Qualcomm's own driver: on the earlier host it drew the 3D scene wrong; not run on `dev`.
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
