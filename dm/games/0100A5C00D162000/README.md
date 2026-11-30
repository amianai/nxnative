# Cuphead (`0100A5C00D162000`)

Update 1.3.7 (v655360) over the base game; its DLC (The Delicious Last Course) is mounted as add-on content 1. SDK 5.5.0, NVN API 53.313. Unity 2017.4.9f1 IL2CPP on NVN. Modules `main`, `subsdk0` (the movie module, `NintendoSDK_movie`) and `sdk`. Plays on the iPhone. On the Mac it was brought up with no host change: the title, the save slots, the opening storybook, Elder Kettle's house, Inkwell Isle One and Forest Follies at 60 fps with no red line. Unity 2017.4's serialized and `Shader` formats (`unityfs.py`, `shader_split.py`) and the rewriter's jump-table form (`patch_nso.py`) were found by armyja on this game (GitHub pull requests #1, #2).

## What it needs

| Setting | Where | Why |
|---|---|---|
| `mem_used 0x5400000` (84 MB) | [`game.tsv`](game.tsv) | the rewritten modules take 80 MB (`main` 59.9, `sdk` 12.7, `subsdk0` 7.3); with the default 64 MB the heap request plus the modules exceeds the pool, `SetHeapSize` fails and the game aborts at its first allocation (a 0.03 GB heap) |
| 4 GB layout: `mem_reserve 0x100000000`, `mem_alias 0x10000000`, `mem_stack 0x10000000`, `app_pool 0xCD500000` | `game.tsv` | no system resource in the NPDM, so no virtual address memory: 256 MB in front + 256 MB alias region + 256 MB stack region + 3.25 GB heap region |
| ZCull storage size never 0 | host, `hle_nvn.c` `zcull_size` (every game) | Unity's NVN pool allocator breaks on a zero-size block; see [Rendering](#rendering) |
| `shader_groups /Data/=data` | `game.tsv` | |

## Memory

- No system resource, so no virtual address memory: Unity sets a heap of the application pool − used memory (3.12 GB) in the 4 GB block and allocates from it.
- On the Mac about 3.2 GB resident and 2.7 GB of Metal allocations, flat over the house and the map.

## Rendering

- **Resolved: the bundled pipeline bases were made for the wrong depth mode.** The game sets near = 0 with `nvnDeviceSetDepthMode`, and the profile had no `depth_mode`, so the Mac app's pipeline archive and its prewarm files were made for NVN's near = −w and a first start found none of its bases (an empty device archive, M4 Pro: `bases 28 compiled, 0 from the archive`, with the prewarm files open and their index of 28 bases loaded; the archive's info line said `this run needs … depth near=0`). The profile now sets `depth_mode zero`. With it (Mac app packed with `--gpu g16s,g17p`, M4 Pro, first start with an empty device archive, 2026-11-12): the pair archive holds every pair's base (16 of 16 probed), and the prewarm list's 34 `R` rows took 27 of their 28 bases from the bundled prewarm file and compiled 1 (130 ms for the bases), against 28 compiled (1,018 ms) with the pair archive alone; the stage took 1 s at pack time and added 2.6 MB for both GPUs. Why one base is still compiled is open (Ocarina of Time's first start compiled 15 of 12,079).
- **Resolved: sprites broke into dark slivers or went missing in about half the runs** (a log in Forest Follies splintered for a whole attempt), **and on the iPhone the picture flickered every fourth frame.** The host reported a ZCull storage size of 0. Unity's NVN pool allocator allocates each depth target's ZCull save area from its pool; asked for a zero-size block, it gave out the offset of a live block, lost that block from its map of allocations, and later freed it with a garbage size. Buffers allocated afterwards overlapped live ones, so copies read staging bytes another copy had overwritten (every fourth frame is the upload ring's period); whether a run broke depended on the allocation order. The size is now never 0 (`zcull_size`).
- **How it was traced:** the pass dump (`DM_NVN_PASSDUMP_ALL=1`, the `Y copy_b2b` / `Y update_ub` lines) listed in command order every copy and inline update of the frame. A copy whose source an earlier GPU write of the same frame covers reads that write, not the bytes the CPU staged: the broken runs had dozens of those a frame, the clean runs none. The game's allocations overlapped, so the allocator was tracked from observation gates (`OBS` in its `patches.py`) on its free-list push and after its map insert, checking at every event that each block allocated so far was still in the game's map.

## Frame rate

- **120 fps on the Mac** (`fps_target 120`, `fps_max 120`), the screen's rate on a screen between 60 and 120 Hz (100 on a 100 Hz monitor), 60 on battery. Unity 2017.4 registers only `QualitySettings.get_vSyncCount` from code (no `targetFrameRate` setter); `unity_fps.py` finds it and the host writes the count from the 120 fps hold (`hle_fpslock.c`). The hand-drawn animations keep their own timing.
- **One FixedUpdate a frame** (`unity_fixed_step on`). The player's motors move in `FixedUpdate` by `CupheadTime.FixedDelta`, and weapons fire on `WaitForFixedUpdate`; with the game's 1/60 s step at 120 fps the player moved every other frame. `unity_fps.py` finds the `TimeManager` (`UNITY_TM_*` in the fixups: `[main+0x3ad8048]`, fixed step `+0x48`, smoothed `+0x50`, inverse `+0x58`, maximum `+0xf8`, fixed time `+0x30`, dynamic time `+0x60`), and the host sets the step to 1 / the shown rate (1/120, 1/100, the game's 1/60 at 60), live as the window changes screen.
- **The step's phase is kept in the middle** (`DM_UNITY_PHASE`, default on): `StepFixedTime` (`main+0x16ffe80`) steps while fixed + step ≤ dynamic time, so with the phase at an edge a frame of an ordinary length ran 0 or 2 steps (108 such frames in 12 s on the 100 Hz monitor). The host nudges the fixed time 0.1 ms toward the middle when the phase leaves 0.25–0.75 of a step: 0 such frames in steady play on the map and in levels. `DM_UNITY_STEP_LOG=1` logs them.
- **Measured** windowless on the Forest Follies start (2026-11-24): a 1.6 s run covered 146 px at 60 fps and 149 at 120; the jump rose 74.5 px and 74.1. Seven places count frames (`FrameDelayedCallback`: the title, menus, the "Run 'n Gun!" card) and end sooner at 120.
- **On a 100 Hz screen the frame step measures in refreshes** (`hle_nvn.c` `fstep_tick`, `by_refresh`). In 1/120 s ticks a 10 ms refresh is 1.2 ticks: frames of 9.2–10 ms counted as late, and the way back from hold 2 wanted 30 frames under 7.9 ms while the GPU, clocked down at 50 fps, took 5–8 ms. A 25-minute session on the MSI, plugged in, fell to 50 fps about a dozen times for some 30 s each, at a cost of 2–6 ms a frame at 100 fps (2026-11-25). A 3 h 15 min session with it (2026-11-26) held 100 fps in 3,525 of 3,917 three-second windows, with no 30-s stretches left; what remained were 221 steps to 50 fps for about 1.2 s each.
- **A stall does not step down at 120 fps** (`nvn_fstep.h` `FSTEP_SETTLE`). Those 221 steps each followed one 52–58 ms frame (the game's own work: GPU 3 ms, submit 0), about once a minute; the catch-up frames after it, up to 18 ms, made three late frames in a row, and at 120 fps three late frames step up whatever the average. A stall and the three frames after it no longer count toward a step; lateness that goes on past them still does (`t_fstep`). Measured on the 100 Hz MSI over 1 h 37 min of play: 94% of 3-second windows at 100 fps (was 90%), 16 steps to 50 fps (about one every 6 minutes, was one a minute), each back at 100 after about 0.6 s (was 1.2 s); the windows still below 90 fps are the game loading.
- **Open:** a 144 Hz screen holds 120 (the cap stops at 120).

## Controllers

- The player's buttons on the Mac come from `env.txt`: `DM_PAD_MAP` for a pad read through GameController (a DualShock 4: `Y=ZR,X=ZL,ZL=Y,ZR=X` shoots with R2 and dashes with L2) and `DM_HID_MAP` for a raw HID clone pad. The game's own remap is in the save (`controller_mapping.sav`).
- `DM_SCREEN=MSI` opens the window on that monitor.

## Files and shaders

- 3,118 shaders (1,558 pixel, 1,560 vertex) from the player's serialized files and the AssetBundles of `StreamingAssets`, plus 4 GLSLC outputs in `main`. Every binding decodes.
- Its Unity 2017.4 layout is the one AI: THE SOMNIUM FILES ([010089B00D09C000](../010089B00D09C000/README.md)) reads with. Before Unity 2019.3 a `Shader` keeps one segment per platform, the form Cuphead's trees gave `shader_programs`.
- Its 2 `ComputeShader` objects are only in files without type trees, of hashes no layout covers; the split prints a `[RED]` line and leaves their kernels out.

## Saves

- The game writes a slot when it reaches the map, not when the slot is picked.

## Mac routes

- On 2026-11-18, the [shared rounding correction](../../../docs/reference/shaders.md#directed-rounding-in-fadd-fmul-and-ffma) in chain `7a2020f13431` changed FMUL in 22 Maxwell shaders. All 3,131 shaders build and all 1,556 interface checks pass. The 60-second route loads slot 1 and stands on Inkwell Isle One with screenshots within tolerance and no red diagnostics. Against main `3443d482` on M4 Pro (macOS 27.2.1, Xcode 27.2), baseline → candidate gives 59.4 → 59.6 fps, frame p99 17.36 → 17.30 ms and peak footprint 2,360 → 2,349 MB. Both builds use the local derived profile. Level play and iOS gameplay were outside this check.
- **Ordered-comparison regression (2026-11-18, PR #2042):** the full 85-second map route passed against main `3f54c610` with the [SPIRV-Cross ordered-not-equal correction](../../../docs/reference/shaders.md#ordered-not-equal-becomes-unordered-in-msl). All 3,131 shaders built on both revisions; seven changed, and their MSL differences were only the ordered-NE expressions. There were no new interface failures, red diagnostics or screenshot regressions. On an M4 Pro, macOS 27.2.1, Xcode 27.2, baseline → candidate: 59.4 → 59.7 fps, frame p99 20.87 → 17.14 ms, peak footprint 2,404 → 2,374 MB. One run per revision establishes no observed regression, not a speedup. Both used the local build's derived profile, so this does not stamp the repository profile's `validated.tsv`. iOS shader compilation was checked with synthetic inputs; iOS gameplay was not rerun.
- **NVN contract validation (2026-11-17, PR #1285):** the full 85-second map route passed against main `2925d7af`, covering Unity's pool/buffer access, builder state and texture uploads. Both revisions used the local build's derived profile; 3,131 shaders were unchanged, with no new red diagnostics or screenshot regression. On an M4 Pro, macOS 27.2.1: 59.6 → 59.7 fps, frame p99 17.19 → 17.16 ms, peak footprint 2,374 → 2,361 MB. This establishes no regression; the [buffer-flush defect](../../../docs/reference/nvn-objects.md#buffer-flushes-publish-the-corresponding-pool-range) is reproduced independently by GPU readback. iOS was not rerun.
- **Current host buffer-copy validation (2026-11-17, PR #2919):** [`smoke.tsv`](smoke.tsv) loads slot 1 from the existing map save and stands on Inkwell Isle One. The full 85-second comparison against `9bd8bb38` passed with 3,131 shaders on both revisions, no new red diagnostics or screenshot regression, and over 53,000 buffer-copy groups committed before later commands (none uncommittable). On an M4 Pro, macOS 27.2.1, baseline → candidate: 59.7 → 59.7 fps, frame p99 17.45 → 17.22 ms, peak footprint 2,354 → 2,359 MB. After integrating main `3fe574df`, the 60-second quick comparison also passed: 59.6 fps on both, p99 17.23 → 17.20 ms, peak 2,343 → 2,345 MB. These pairs establish no regression, not a measured speedup. Both revisions used the local build's derived profile, so this does not stamp the repository profile's `validated.tsv`; iOS was not rerun. The general mechanism and synthetic regressions are in [buffer copies over uploaded texture storage](../../../docs/reference/nvn-objects.md#buffer-copies-over-the-storage-of-textures-uploaded-from-it).
- A fresh save through the title (L+R), a new slot, the storybook and the house to the map (at about 160 s): `DM_KEYS="20:L+R,26:A,32:A,38:A,44:A,50:A,56:A*20/3,120:LRight~4,125:A,127:LRight~3,131:A*10/2,152:LLeft~3,155.5:A"`.
- From that save, across the bridge (its entry is narrow between the posts) into Forest Follies (play from about 68 s; Y shoots): `DM_KEYS="20:L+R,26:A,32:A,35:A,40:LRight~1.5,42:LDown~1.5,45:LRight~3,49:LUp~1,51:LRight~3,54.5:LLeft~0.5,55.2:LUp~0.25,55.6:LRight~2,58:LUp~0.2,58.4:LRight~0.25,58.8:LUp~0.2,59.2:LRight~0.25,59.6:LUp~0.2,60:LRight~0.25,60.4:LUp~0.2,61:A,63:A"`.

## Found on this game

- [Directed rounding in FADD, FMUL and FFMA](../../../docs/reference/shaders.md#directed-rounding-in-fadd-fmul-and-ffma). The Maxwell shader and map-route comparison is in [Mac routes](#mac-routes).

General host changes first needed here; each applies to every game:

- **The Mac app's prewarm files** (`--prebake`), checked here on a light game: [A first start builds every base of the prewarm list before the first frame](../../../docs/reference/rendering.md#a-first-start-builds-every-base-of-the-prewarm-list-before-the-first-frame).
- **A size the hardware never reports as 0 is never 0 on the host** (`zcull_size`): [Sizes the hardware never reports as 0 (ZCull save area)](../../../docs/reference/nvn-objects.md#sizes-the-hardware-never-reports-as-0-zcull-save-area).
- **Overlapping copies in the pass dump** as the sign of a broken game allocator: [05, Intermittent rendering glitches](../../../docs/agents/05-debugging.md#intermittent-rendering-glitches).
- **`mem_used`** for rewritten modules over 64 MB, which the NSP script set after the rewrite until the host charged the used memory it reports ([Heap sized from the application pool less used memory](../../../docs/reference/memory.md#heap-sized-from-the-application-pool-less-used-memory)); the key now only sizes the heap.
- **A table base register that another loop holds a small constant in** (`main+0x59dc90`; the NSP script stopped at `jump table 59dc90` from e5620b1a until the fix, GitHub issue #1532): [rewriter.md](../../../docs/reference/rewriter.md#a-table-base-register-that-another-loop-holds-a-small-constant-in).
- **Pipeline archive keys name a library by its bytes**: its sprite shaders' libraries are one file's bytes under several keys, and the archive's index named whichever Metal's shared function was noted with last, so 8 or 9 of the 28 prewarm bases were compiled again at every start: [rendering.md](../../../docs/reference/rendering.md#bases-of-byte-identical-libraries-compiled-again-at-every-start).
- **Unity 2017.4 serialized and `Shader` formats** (`unityfs.py`, `shader_split.py`) and the rewriter's jump-table form (`patch_nso.py`), by armyja: [shaders.md, Containers by engine](../../../docs/reference/shaders.md#containers-by-engine), [Offset jump tables with the bounds check on another register](../../../docs/reference/rewriter.md#offset-jump-tables-with-the-bounds-check-on-another-register).

## Open

- "SDK 5.5.0 (the oldest so far)" in `game.tsv` and docs/development.md is stale: DARK SOULS: REMASTERED (4.5.0) and Mario Kart 8 Deluxe (4.4.0) are older.
- The tracing text in [nvn-objects.md](../../../docs/reference/nvn-objects.md#sizes-the-hardware-never-reports-as-0-zcull-save-area) names observation gates "in its `patches.py`"; the profile has no `patches.py` now.
- `game.tsv` has no `sys_resource` row, so the host reports its default, 32 MB (`game.py`, `hle_svc.c`), although the NPDM declares none and the notes describe the game as having no virtual address memory. Not checked against the game's behaviour.
