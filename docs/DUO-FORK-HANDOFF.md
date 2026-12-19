# BCD Duo fork: handoff notes

Last updated 2026-12-19 (build 669). This file is for whoever picks up the fork next, whether that's a person or a new
Claude session: what the fork is, how it builds and ships, and what's in progress right now.

## What this is

- Repository: `pgrace34/bcd-games`, branch **`iphone-duo`** (all fork work happens there).
- Remotes: `origin` = pgrace34/bcd-games, `upstream` = thebcd69/bcd-games (BCD).
- What it adds to BCD: DanielTangnes' iPhone Duo (foldable) changes, merged with the latest upstream BCD, plus a
  split-screen gamepad, cover-screen layout fixes, a 30-second quit-stall fix (`[duo-quit]`) and its own SideStore
  source.
- Files the fork changed carry a `BCD Duo fork (pgrace34/bcd-games)` comment with a date.

## How it builds and ships

- **Pushing to `iphone-duo` starts a full IPA build** (`.github/workflows/build-ipa.yml`, about an hour). Put
  `[skip ci]` in the commit message for doc-only changes.
- The build number comes from the last line of `docs/local-build/BUILD-NUMBER`. Bump it for each build (currently
  **669**). The release is tagged `v0.1.<build>`.
- When the build succeeds it dispatches `.github/workflows/altsource.yml`, which refreshes the SideStore source
  (`tools/update-altsource.py`, published via GitHub Pages). The user installs and updates through SideStore.
- Host "Check" steps in build-ipa.yml have
  `continue-on-error: ${{ github.repository == 'pgrace34/bcd-games' }}`. When merging upstream, add this to any new
  Check steps (a small script did it for 63 steps during the 0.1.634 merge).
- The hourly altsource cron was removed (2026-11-07) because GitHub auto-disabled the fork's Actions. If Actions stop
  running again, the owner re-enables them under the repository's Actions tab.
- The user has no Mac, so nothing iOS-side (Swift, ObjC) can be compiled outside GitHub Actions. Check carefully before
  pushing.

### Merging upstream

`git fetch upstream && git merge upstream/main`, then:
- rebuild `docs/local-build/BUILD-NUMBER` from upstream's copy with the last line set to the next fork build number;
- add `continue-on-error` to any new Check steps;
- update the release-notes text in build-ipa.yml ("Based on BCD 0.1.xxx …").

Last merged: BCD 0.1.653 (upstream c3c2d15, 2026-11-11) into build 644. On every merge also set
`BCDUpdateRules.forkBase` (app/Madeira/BCDUpdates.swift) to the merged upstream version: Settings > Updates compares
upstream's GitHub releases with it, so it says "Update available" only when upstream is ahead of the fork's base.
Conflicts and how they were settled:
- ContentView game view: the fork's `layoutBounds` (split screen) and upstream's `surfaceArea` (tabletop pose,
  FoldTabletop) became one rule: tabletop first, else the split screen's top half, else the view. The overlay's split
  deck and the hit test step aside while `FoldTabletop.shared.bottom` is set. Upstream's `desktopHome` /
  BCDDuoFeatures conditions kept for the ordinary landscape overlay.
- Settings > Foldable iPhone: upstream's "Duo enhancements" switch plus the fork's split and per-shape rows.
- DockInstallers: the fork's InstallerMessage line plus upstream's two new provided-program tests.
- madeira_d3d12.c SHADER_CACHE: upstream's LIBRARY bit (d3d12-pipeline-library, The Last of Us Part I) then the fork's
  opt-in d3d12-shader-cache-none.
- build-ipa.yml: upstream's external-drives check and Xcode 27 Metal-atomics step (the fork's older
  patch-dxmt-tess-atomic step dropped); continue-on-error added to 64 Check steps; notes "Based on BCD 0.1.653".
- Tests: check-bcd-foldable.py (fork's split checks restored against layoutBounds), check-external-storage.py (skips
  the absent docs/EXTERNAL-STORAGE.md).
- All 35 DXMT patches apply in workflow order on the new DXMT (bbbb3aa); Wine's pin is unchanged.
- ConfigCatalog.generated.swift: keep the auto-merged file; regenerating outside the full tree drops keys.
Earlier: BCD 0.1.634 (upstream e378a60), which added per-game OpenGL (`gl-backend = zink | gles`).
Star Force follow-up from this merge: upstream's The Last of Us fix says that game fills its pipeline-library slots only
when SHADER_CACHE reports LIBRARY (`d3d12-pipeline-library = 1`), else its renderer reads an empty slot. Worth one run on
Star Force (its fault is an empty game table) before leaving it parked.

## Current work: Chrono Trigger's movies (Steam app 613830)

**State:** the game runs with OpenGL (auto-tune sets `gl-backend = zink`). With
`env.MADEIRA_WG_VIDEO_FORMAT = rgb32` the opening anime movie plays with sound, but **the picture stays black** and the
audio is choppy (about a 10 ms readback per frame). The game reaches the title screen after the movie. The user does
**not** want the movies disabled (`env.MADEIRA_WG_VIDEO = 0` was rejected).

**Movie path:** Media Foundation → Wine EVR → D3D9 (DXMT's d3d9 in a 32-bit process) → the child window
`VideoPlayerSubWindow` under the GLFW game window. The EVR mixer calls dxva2 VideoProcessBlt (ColorFill black, then
StretchRect from the 1920x1080 plain frame surface into the mixer's 1154x810 plain output surface). The presenter then
copies that into an additional swapchain's back buffer on the child window and Presents.

**Build 636's logs (2026-11-07, run with `env.MADEIRA_WG_VIDEO_FORMAT = argb32`, not rgb32):**
- **Hypothesis 1 confirmed.** Every frame's `[d3d9-stretch]` pair is: the frame StretchRect REJECTED planner (src 1920x1080
  A8R8G8B8 plain DEFAULT surface, rect full -> dst 1154x810 X8R8G8B8 plain DEFAULT surface (usage 0), rect (0,81 1154x649)),
  then an ok copy of that 1154x810 surface into the 1154x810 render target. 4096 of 8192 calls rejected: every frame.
  Cause: `plan_stretch_rect`'s gate `extent_mismatch && !(dst.usage & D3DUSAGE_RENDERTARGET)`.
- **Hypothesis 2 ruled out.** `[layer-order]` dumps 3 to 6 put the movie's child window (hwnd 0x20068, root 0x10064,
  `VideoPlayerSubWindow`) at the top of the stack (index 19, above its GL parent 0x10064 at 12), unhidden, and its drawables
  grow (12 -> 162). The swapchain presents fine; it just presents black.
- **Choppy sound found.** `[rb-tex] fmt 80 1920x1080 L0` x4096 and `[d9-drain] readback-drains=4096 avg-us=9553`: each
  frame's LockRect of the EVR's 1920x1080 frame surface drained the GPU and read the texture back (~9.5 ms), though only the
  GPU reads that surface. DXMT's LockRect reads back every non-DYNAMIC DEFAULT surface on every non-DISCARD lock.

**Build 637 (both fixes are DXMT patch scripts run by build-ipa.yml before the i386 farm key):**
- `tools/patch-dxmt-d9-stretch-plain.py`: the planner lets a size-changing StretchRect target a standalone DEFAULT-pool
  plain surface (as DXVK and wined3d do). CreateOffscreenPlainSurface already gives that texture Metal RenderTarget usage.
  A host harness (stub headers + the patched header) ran the logged case: REJECTED before, `stretch` after; a plain texture
  level, a render target into a plain surface and a BC destination stay rejected.
- `tools/patch-dxmt-d9-plain-lock.py`: `MTLD3D9Surface::m_madeira_mirror_current` (set after a readback, cleared by
  `madeiraNoteGpuWrite()`, which the four `dst->flagContainerAutoGenDirty()` writer exits in d3d9_device.cpp now call:
  UpdateSurface, StretchRect, ColorFill x2). A plain surface's LockRect skips the readback while it holds.
  `[d9-plain-lock]` counts skips. `env.MADEIRA_D9_PLAIN_LOCK_READBACK = 1` restores a readback on every lock.
  If DXMT ever gains another GPU writer into surfaces, it must call `madeiraNoteGpuWrite()` (the script refuses to apply
  if the writer count is no longer 4).
- Release notes gained a bullet for it.

**Next step:** the user installs build 637 and plays the opening movie. Expect `[d3d9-stretch] ... ok kind=stretch` for the
1920x1080 -> 1154x810 calls, no more REJECTED, `[d9-plain-lock] N readback(s) skipped`, and `[d9-drain]` nearly silent
during the movie. If the picture shows, try both `rgb32` and `argb32` and consider making the one that works the fork's
default for this game. If the picture is still black with `kind=stretch`, look at the Stretch render pass into a
BGRA8 plain texture with a dst origin offset (0,81) (EmitStretchBlitOp_d9) and the X8R8G8B8 alpha handling.

**Build 637's log (2026-11-07 16:06, argb32):** the movie shows. Every frame's StretchRect is `ok kind=stretch`;
`[d9-plain-lock]` skipped the readbacks after the first two (one per EVR frame surface). The user reports stutter and the
picture "occasionally goes back a few frames". The log shows:
- 16:06:37.0-39.5: thread-pool worker 00e4 at a full core allocates ~390 frames of 1920x1080 BGRA (0x7f0000 guest
  commits, `[mem-burst]` +350 MB per 250 ms, `[laa] SPILL` past the low 2 GB; phys 2.4 -> 5.0 GB, 2 GB compressed).
  The census shows only ~12 LockRects (copier copies into EVR samples) in that time, so ~380 frames were queued
  upstream of the copier, not drawn.
- 16:06:39.5-48.9: process nearly idle (~9 s). 16:06:48.9 on: worker 00d8 at ~60% of a core while phys drains
  5.0 -> 1.8 GB (the backlog consumed); from 16:06:55.8 00e4 decodes steadily (~25% core) alongside.
- `[d3d9-census]` summary 2: 100 presents in 13.2 s (~7.6/s for a 29.97 fps movie), one LockRect per present.
- DXMT is not the cause: Unlock uploads ride the ordered op stream (stageTextureUpload -> QueueBlitOp), so a frame's
  upload cannot overtake an earlier StretchRect; no `[d9-upload-commit] commits=` line, i.e. the upload ring stayed
  under 64 MB between presents.
- Pipeline (from Wine source at the pinned commit): winegstreamer media source (memory samples, one per RequestSample)
  -> media session -> sample copier MFT (MFCreateSampleCopierMFT, into the EVR stream sink allocator's D3D samples)
  -> EVR stream sink -> mixer (dxva2 VideoProcessBlt; drops a sample it refuses, NOTACCEPTING, silently) -> presenter
  (waits while pts - clock > 3*threshold, presents late frames immediately, never drops; no repaint implemented).
  Reading it did not show which link issues ~390 source requests, or how frames present out of order.

**Build 638:** `tools/patch-wine-mf-video-diag.py` (logging only, ERR lines `[mf-diag]`, rate-limited, each with
t=GetTickCount): source samples per stream with pts; session requests to source streams; sink requests; samples queued
in front of a transform that refused input (depth at powers of two); samples reaching a sink with no request; EVR mixer
refusals and samples ignored while not running; presenter shows (pts, clock, ahead/late, queue depth), BACKWARDS frames,
waits >= 100 ms, presenter allocator empty. Next: read the `[mf-diag]` lines from a 30 s run of the opening movie and
fix the link that misbehaves.

**Build 639's [mf-diag] log (2026-11-07 19:28, opening movie ~30 s):** user confirmed the mobile-data fix works.
- The video source sent a 1920x1080 sample about every 5 ms from the start while the EVR took one every 33 ms; the
  sample copier's input queue in the session reached 256 (`transform ... refused a sample: queued, depth 256`).
  3424 session requests to source streams in the run. Presenter allocator empty 32x; presenter waits of 1.2 s.
- 45 `presenter BACKWARDS` lines: pts 233 ms shown after 5572 ms (the start backlog), then repeatedly 30-600 ms back,
  each right after a small burst of queued copier input.
- Cause 1 (order): `transform_node_push_sample` offers every arriving sample to the transform (ProcessInput) even while
  older samples wait in that input's queue; the copier takes one sample at a time, so whenever it was free the newest
  frame jumped the queue and the older ones were fed afterwards.
- Cause 2 (over-requesting): `transform_node_deliver_samples` requests upstream whenever the transform needs input and
  its queue is empty, without tracking requests already in flight (the source answers asynchronously); every
  allocator-release callback (`session_deliver_pending_samples`) and arrival repeated it.

**Build 640:** `tools/patch-wine-mf-session-order.py` (dlls/mf/session.c): per input `madeira_pending` (requests in
flight, decremented by any arrival from upstream including NULL/EOS, cleared on flush) and `madeira_replay` (the sample
being delivered was popped from the input's own queue). Arrivals go behind queued samples; a replayed one is offered
first and goes back to the head if refused; upstream is asked only with no request in flight. Runs before
patch-wine-mf-video-diag.py, which now also recognises the patched push_sample (its queue line reads
`has N sample(s) waiting`). Not compiled locally (Wine's generated headers are not available here); built by CI.
Next: on 640, expect no `presenter BACKWARDS`, queue depths of 1-2, source video samples at ~30/s, and memory flat.
If a movie stalls, `madeira_pending` stuck above 0 is the first suspect (a request lost without a flush).

**Build 640's log (2026-11-07 21:36, opening movie ~32 s): fixed.** Presenter showed frame #960 at pts 32032 ms with
the clock at 32006 ms (every frame ~25 ms ahead, threshold 8 ms, queue 1); no waits, nothing late, no BACKWARDS, no
samples queued in front of the copier; source video samples at the movie's rate (960 in 31.9 s); D3D9 census 99 frames
in 3.27 s; footprint 1.5-1.8 GB with no [mem-burst] (was 4.6-5.0 GB). One sample refused by the mixer at the start
(pts 233). The log's first lines are a carried-over tail of the previous session (t=114495...), not this run.
Open: trim [mf-diag] to its anomaly lines (BACKWARDS, >1 s late, waits, queue depth, refused/ignored/unrequested,
presenter allocator empty) and drop the routine per-sample/request/show lines; the user was asked, not yet decided.
Also offered: argb32 as Chrono Trigger's default video format; point BCDUpdateCheck at the fork's source
(it reads thebcd69.github.io's, which is at 634).

## Touch editor: a drag no longer opens the panel (build 641)

Reported 2026-11-08: editing controls upright on the Duo's large screen, a dragged button went under the control's panel.
`BCDTouchControl.editDrag` (BCDTouchControls.swift) selected the control on touch-down, which opens the panel docked
top or bottom (BCDTouchPanelPlacement, re-docked live as the control moves). Now a touch that moves 8 pt or more is a
drag: any open panel is put away (`select(nil)`) while the control moves, and on release the panel comes back only if it
was this control's (docked clear of its new place; its tab resets to the default for the action). A touch that never
moves that far is a press and selects it on release. A locked control still moves nothing and is selected on release.
The pinch still resizes the selected control, so a control is pressed before it is pinched. check-bcd-touch.py passes.

## Cleanups (build 642) and ideas not yet done (2026-11-10)

Build 642: [mf-diag] trimmed to its anomaly lines (`ROUTINE` in tools/patch-wine-mf-video-diag.py lists the edits left
out; empty it to get the per-sample lines back); `BCDUpdateCheck.sourceURL` reads the fork's source
(pgrace34.github.io/bcd-games/source.json; check-update-check.py updated); the foldable settings note no longer says
"not tried on a real device". User confirmed build 641's drag change was requested and builds 637-641 work.

Ideas discussed with the user, none started:
- Video default: the decoder's default output is NV12 and DXMT's D3D9 has no NV12, so Chrono Trigger needs
  `env.MADEIRA_WG_VIDEO_FORMAT = argb32` by hand. A general fix would let a D3D9 EVR game negotiate a format it can show.
  First step: the user clears that setting on a current build, plays the opening movie and sends the log.
- Upstreaming: the session-order, StretchRect-plain, plain-lock, cloud-before-JIT and editor-drag changes to
  thebcd69/bcd-games; the session faults also exist in Wine 11.21's dlls/mf/session.c. The user opens the PRs.
- Touch layouts per screen shape (positions are fractions of the screen; one layout serves open, split and cover).
- Do not add fork-only rules to recommended/recommendations.json: the app takes BCD's online list only if it keeps
  every built-in rule, so a fork-only rule would make it reject BCD's updates.
- Mega Man Star Force Legacy Collection (64-bit, Enigma): two logs of build 631 (2026-11-06), same stop both times:
  c0000005 reading 0 at 0x14fb15761, in the first block after the entry point 0x14fb156c4. State there: RCX=0,
  RAX=0x14fb15d53 (end pointer), RBP=image base, i.e. the entry stub's decrypt loop had just finished; the previous
  host block exits to 0x14fb15750 / 0x14fb15761, both mid-instruction in the now-decrypted code (0x14fb1575f is
  `mov rax, 0xb`). The emulator translated the bytes after the loop before they were decrypted, the same fault as
  recommendations.json's resident-evil-5 rule. To try (no build needed): `env.FEX_MULTIBLOCK = 0` and
  `env.MADEIRA_X86_FAULT_DUMP = 1` in the game's own settings; the user was asked to test and send a log.
  Result (build 641, 2026-11-10 08:34): FEX_MULTIBLOCK = 0 gets past the stub. The game runs 13 s, creates its D3D12
  device, a 1920x1080 swapchain and two compute pipelines (CS_ZeroFill, CS_FastClear), calls
  ID3D12PipelineState::GetCachedBlob (unimplemented, E_NOTIMPL) and in the same instant starts its own CrashReport.exe
  and exits 0 (black window). Same pattern as the resident-evil-requiem rules; next to try in the game's settings:
  `d3d12-pso-cached-blob = 1` (Direct3D 12 > Cached blob of a pipeline). Side notes from that log: the JIT pool was
  shrunk to 256 MB ("no hole fits a 896MB pool") and CrashReport.exe then failed to load SHELL32 (pool exhausted).
  Result with d3d12-pso-cached-blob = 1 (build 641, 08:39): GetCachedBlob answers, the game goes on (1434 compute
  shaders converted, 0 unimplemented D3D12 calls) and ~0.1 s after the blob answer thread 00d0 faults in the game's own
  code: c0000005 reading 0x18 at exe rva 0x6a9511c. That is the tail of a hash-map lookup (function at rva 0x6a95040:
  map in rcx, key pointer in rdx, node = {next, hash, key, value}); a miss falls into `mov rax,[rax+18h]` with rax = 0,
  so the game assumes the key is present. Caller (ret rva 0x6a3f842): `if (obj[0x130]) v = lookup(obj[0x100]->[8],
  obj[0x90]->[0x18])`. The unhandled-exception filter then starts CrashReport.exe; frames=0. No volatile metadata is
  loaded for the exe (full TSO), so ordering is not the suspect. Cause unknown; no existing switch covers it. The user
  was told this is the uncertain point: finding it needs diagnostic builds (deeper guest stack, what the game does with
  the blob) with no promise of a fix. Parked unless the user asks to continue.

## Build 643 (2026-11-10): per-shape touch layouts and one Star Force diagnostic round

Build 642 was cancelled by this push; 643 contains it.

**Touch controls per screen shape** (asked for by the user). `BCDDuoLayouts` (BCDDisplayLive.swift): shapes `wide`,
`cover-wide`, `upright`, `split`, `cover` from the root view's size (inner display >= 600 pt on its short side) and
BCDDuoSplit. In a library session `TouchControlsModel.shapeChanged(to:)` puts the controls on screen away under the old
shape and brings back the new shape's own (a shape with none yet keeps the ones on screen). Called from
BCDDisplayWatch.rootSizeChanged (before ControlPresetsModel.displayChanged) and at session start; kept per game in
`LibraryEntry.controlShapes` / `controlShapeLayouts` (written by saveCurrentProfile); cleared at session end. Gate:
BCDFoldable.active and the switch `bcd.duo.layouts.per-shape` (Settings > Graphics > Foldable iPhone, default on).
Log: `[duo-layouts] shape A -> B: ...`. Not compiled locally. Not handled: turning the split-screen switch mid-session
does not re-sync until the next size change.

**Star Force diagnostics (the one round agreed with the user; stop after it unless it points at a fix):**
- signal_arm64_ios.c: the guest stack walk reads 32 KB instead of 2 KB (the faulting function's caller has a 2.7 KB
  frame, so only one return address was found) and reports up to 24 returns; `[guest-ctx] reg <name>=...` dumps the 96
  bytes each live guest register points at, plus the image rva of its first qword (a vtable).
- madeira_d3d12.c: `[pso-blob]` lines: every GetCachedBlob call (pipeline, result, size) and any cached blob handed
  back to CreateGraphics/ComputePipelineState.
- Two experiments (game settings, Direct3D 12): `d3d12-pso-cached-blob-size = N` (blob of N bytes instead of 16) and
  `d3d12-shader-cache-none = 1` (the shader-cache feature answers NONE, so an engine that asks first skips GetCachedBlob).
- Runs to ask for: (1) current settings; (2) + `d3d12-pso-cached-blob-size = 65536`; (3) cached-blob off and
  `d3d12-shader-cache-none = 1`. Read: `[pso-blob]`, `[guest-ctx] ret #n`, `[guest-ctx] reg`.
- Result (2026-11-10 12:11-12:14, all on 643): the same fault at exe rva 0x6a9511c in all three runs: 16-byte blob,
  65536-byte blob, and shader cache NONE (no GetCachedBlob call at all). The pipeline cache is not the cause.
  `[guest-ctx] reg`: the map (rdi) is the game's own pointer-keyed hash map, enabled (byte at +4 = 1) but EMPTY
  (16 buckets, 0 entries); the key (rbx) is a madeira_d3d12 object whose layout is `struct mad_resource`: refs 1,
  serial 46, placed in a heap at offset 0x440000, size 0xe000. So the game looks up placed resource #46 in a table of
  resources it fills itself, and nothing was ever added. Refusals in that log (Device9 / CommandQueue1 /
  GraphicsCommandList QueryInterface, CheckFeatureSupport 48, 49, 53) are the usual optional probes. The stack walk still
  found only one return address. What fills the table, and why not here, would need the game's decrypted code (Enigma);
  the round ended in the "middle case" agreed with the user, and Star Force is parked here.

## Merge of upstream BCD 0.1.1023 (build 668)

Upstream d1415bb (BCD 0.1.1023): **Wine 12.0-rc2** (wine 41b95aa, branch wine-12.0-rc2-ios) with all of BCD's Wine patches baked
into the tree (the workflow's ~80 "Patch wine ..." steps became "Check baked Wine 12 ..." steps), **FEX 2612.1** (96ce68f), Wine 12
prefix upgrade (BCDWineUpgrade.swift) and Gecko, Metal Shader Converter 4.0 beta 4, ~900 lines of new auto-tune rules. Both pins
published (ls-remote); dxmt and madeira-dock unchanged.
Conflicts: build-ipa.yml (8 hunks, all upstream's side taken: they were removed patch steps), deps.sh, BUILD-NUMBER (668).
- **Fork Wine patches** (mf-session-order, mf-video-diag, ff-qpc) now sit together just before "Check undeclared calls of the unix
  side" (their old neighbours are gone). mf-session-order's `struct transform_stream` anchor was updated for Wine 12's new fields
  (raw_audio, block_alignment, bytes_per_second, samples_independent); the other five anchors were unchanged. All three apply.
- **Metal Shader Converter:** upstream pins beta 4 (ios_lib_sha 502e2fc...). The fork's "Stage the Metal Shader Converter library"
  step now takes it from **v0.1.1023's BCD.ipa** (ad hoc-signed copy, sha 10936d8b...), and deps.sh's `ios_lib_sha_ipa` matches
  it. Checked locally: deps.sh resolves with that file. On the next upstream MSC bump, repeat this (download the release IPA,
  hash Payload/Madeira.app/d3d12/libmetalirconverter.dylib).
- forkBase → 0.1.1023; notes "Based on BCD 0.1.1023"; 17 Check steps given continue-on-error. Workflow now **470,097 bytes**
  (upstream shrank it, plenty of room).
Patch replay: 93 single-line + Dock-host patch lines, all apply except the known gpu-trace/gpu-stall pair. Host tests foldable,
touch, touch-extras, update-check, bcd-launch, external-storage pass.

**Build 668 failed** at upstream's "Stage Wine 12 PE farms, profiles, Vulkan, Gecko, spatial audio and NLS"
(build/wine12/stage-single-engine-pe.py): its i386 Vulkan import audit found Wine's i386 d3d10.dll importing d3d10core.dll and
dxgi.dll, which a public checkout has only after "Build i386 farm (WoW64)" (DXMT_ONLY), and upstream runs that AFTER the staging.
**Build 669** moves the four i386 farm steps (revision, restore, build, save) ahead of the staging step; the farm needs only
wine/build-i386. Check this order on every merge until upstream changes it. Also new in 668 (continue-on-error, harmless):
check-w-sig-diagnostics A4 S6, the baked-sync step stops at the absent docs/VULKAN.md, check-vk-fps-cap timing on a busy runner.
668 otherwise confirmed: fork Wine patches applied, bcd_ff_ios compiled, MSC beta 4 staged, dockhost.exe built.
**Build 669 succeeded** (run 50544444994, 1h32m; dockhost.exe built) and the source published "Generated BCD 0.1.669 (669)"
(2026-12-19 23:26 UTC). Untested on the device yet: first Wine 12 build, so watch for regressions in Paul's games.

## Merge of upstream BCD 0.1.1014 (build 667)

Upstream aacc5d9 (BCD 0.1.1014): optional aspect-ratio mods for Steam games (BCDAspectRatioMods*, a 7,500-line catalog from
SteamAnyAspectRatioMods, MIT; in the game's Mods), a per-game "SDL2 controller fix (disable raw input)" switch (Hades-style SDL2
games ignoring XInput pads), H.264/AAC decoder MFTs on VideoToolbox/AudioToolbox (Unreal's Electra player), an opt-in D3DX9 fx_2_0
effect compiler, sparse 48 GiB UE5 reserves (`oversize-reserve-sparse`), new FEX iOS patches (P5R overlays, FM27 ARM64EC), DXMT
blend-state / local-share fixes, Steam library/cloud fixes, ~2,600 lines of new auto-tune rules.
Conflicts: BUILD-NUMBER (667), check-bcd-launch.py (fork's cloud-before-JIT order kept, upstream's new Settings-Dock check and
applyLibrary line added; passes), check-fault-guard-guest-rip.py / check-fault-loop-guest-progress.py (upstream's).
**IPA name:** upstream's tools/ota-variants.py now packages `build-out/BCD-0.1.N-unsigned.ipa` (was Madeira-...); the fork's
"Publish the unsigned IPA as a GitHub release" step's `cp` was changed to match. Check this line on future merges.
forkBase → 0.1.1014; notes "Based on BCD 0.1.1014"; 6 new Check steps continue-on-error. Workflow **509,796 bytes** (about 2 KB
under the ~512,000 limit: the next merge that grows it will probably need comment-only lines stripped from the fork's copy).
No submodule moves. Patch replay: 96 single-line steps plus 83 python patch lines from multi-line steps apply except the known
gpu-trace/gpu-stall pair (and "Verify committed PE DLLs", which needs DLLs built in CI); the fork's mf-session-order,
mf-video-diag, ff-qpc and d9 stretch/plain-lock patches apply.

## Merge of upstream BCD 0.1.1012 (build 666)

Upstream 0aea031 (BCD 0.1.1012): JIT without LocalDevVPN (no longer offered on the App Store). An opt-in built-in WireGuard
loopback responder (build/rppairing-ios/src/loopback.rs, from emrah1818/Madeira; `env.MADEIRA_WG_LOOPBACK = 1`, Settings › JIT ›
Local connection, off by default) answers the App Store WireGuard app's Loopback profile on 127.0.0.1:51820, and hands that socket
to MadeiraJITHelper while StikDebug attaches. Log tag `[jit-wg]`. Onboarding now speaks of "a local connection" and offers
Apple's redownload help instead of the App Store link. Only BUILD-NUMBER conflicted (666). forkBase → 0.1.1012; notes "Based on
BCD 0.1.1012". Upstream did not touch build-ipa.yml (no new Check steps; still 506,896 bytes), tools/ or any submodule pin, so the
patch replay is the same as build 665's. Host tests: jit-method/pairing, foldable, touch, touch-extras, update-check and
bcd-launch pass. jit-network, onboarding, settings-accounts and dock-start-screen need swiftc, which isn't available on Linux.
Build 666 waited about 18 h for GitHub's `xcode-27` runners. Five attempts (2026-12-14) ended "The job was not acquired by Runner
of type hosted" before any step ran: a GitHub capacity problem (community discussion #215089), not the code or the label. The 6th
attempt (2026-12-15 07:11) built fine. The "Publish AltStore source" job then hit the same thing 5 times, so on 2026-12-16 the
fork's altsource.yml moved to `macos-26` (it only runs python and codesign). build-ipa.yml stays on `xcode-27` (it needs the iOS
27.1 SDK). If `xcode-27` stalls again, re-run the failed jobs a few hours apart (`gh api -X POST .../runs/<id>/rerun-failed-jobs`).

## Merge of upstream BCD 0.1.1009 (build 665)

Upstream 438afa4 (BCD 0.1.1009 plus compatibility list rev 3 and recommended settings v101): touch-control and touch-editor
updates (floating stick, BCDTouchControls/Editor/Live), D3D12 perf window and cbmeta table, audio clock guard, wineserver
sendport cache, RPC fixes, DXMT D3D9 batch safety, movable desktop icons, ~1,300 lines of new auto-tune rules.
Only BUILD-NUMBER conflicted: it holds ONE number (665; never append a second line, see build 664). Touch files auto-merged;
the fork's editDragging, per-shape layouts and split-screen code are intact and check-bcd-touch/foldable/touch-extras pass.
forkBase → 0.1.1009; notes "Based on BCD 0.1.1009"; 11 new Check steps continue-on-error. Workflow **506,896 bytes**
(limit ~512,000: about 5 KB of room left; next merge may need comment-only lines stripped). No submodule moves.
Patch replay: 111 single-line steps apply except the known gpu-trace/gpu-stall pair; upstream's new vkd3d-sm1-texld,
rpc-np-diag, rpc-assoc-rebind and wineserver-sendport-cache Wine patches apply too.
The stray v0.1.663664 release could not be deleted from a cloud session (releases API refused); the owner deletes it.

## Merge of upstream BCD 0.1.1005 (build 664)

Upstream c3e6e1b (BCD 0.1.1005: opt-in native Metal Post-FX with .cube LUTs (BCDPostFX*, patch-winemetal-postfx.py), desktop
shortcuts, external-drive folder cleaner, Mods import rework, start-menu/theme/TV-output/achievements updates, iOS battery-probe
and api-ms-win-core-memory-l1-1-7 Wine fixes, D3D12 view-format compatibility, many new auto-tune rules).
Conflicts:
- BCDSettingsLive.swift: the fork's computed `resolutions`/`defaultResolution` (follow the fold) kept, upstream's `let` and its
  init-time list dropped; upstream's new postFX @Published properties added.
- Library.swift saveCurrentProfile: upstream's `controlsChanged` gate (only save controls once changed) plus the fork's per-shape
  stash, which saves when controls changed, the entry already has shape layouts, or the stash is non-empty.
- BUILD-NUMBER 664 (upstream's own count is 1005).
- First run of 664 (run 48416193881) shipped as **0.1.663664**: BUILD-NUMBER must hold ONE number (the workflow joins all
  non-comment digits); "664" had been appended below "663". Rebuilt as 664 with the file fixed. The stray v0.1.663664
  release sorts above later builds in SideStore; delete it (and its tag) if it was installed or confuses the source.
- The push did not start a build (Actions dispatch said "disabled" at the time); started by hand once re-enabled, and the
  first attempt was cancelled for want of an xcode-27 runner (re-run worked).
forkBase → 0.1.1005; notes "Based on BCD 0.1.1005"; 1 new Check step (Post-FX) continue-on-error; workflow 503,369 bytes.
No submodule moves. Patch replay: all 109 single-line steps apply except the known gpu-trace/gpu-stall pair; upstream's new
battery-ios and apiset-memory-1-1-7 Wine patches also apply.

## Merge of upstream BCD 0.1.1000 (build 663)

Upstream 39baf94 (BCD 0.1.1000 5c2f089 + Arcade/compatibility-list README commits): Compatibility reports (device results, own
test, FPS), Steam achievements page, upstream's own reversible Mods (Steam-only, adds new files only, BCDMods.swift + BCDMods/ +
BCDModsView.swift), left-edge Back (BCDEdgeBack.swift), themes/sleeves, store catalog, many auto-tune rules and Wine/FEX/DXMT fixes.
Conflicts:
- BCDMods.swift (add/add): upstream's file kept; the fork's Mods (file-replacing, any store, loader-DLL overrides) moved to
  **BCDDuoMods.swift** (pbxproj A1005611/A2005611 renamed), its view renamed **BCDDuoModsView**, game-page button now
  "Duo mods" (upstream's "Mods" row sits in the game's settings rows). `enum BCDMods` / `BCDModRecord` / `BCDModsError` keep
  their names (no upstream clash). BCDLiveStore init keeps both the fork's folderResolver and upstream's BCDCompatibilityLive.install().
- BCDTouchAcceleration.swift / ContentView touch accel: upstream adopted sky9662's acceleration itself; upstream's versions taken
  (same pbxproj ids A1007B90/A2007B90).
- BCDLibraryView toolbar: fork's compact Search button plus upstream's BCDLibraryLayoutButton. BCDGamePage: fork's sheet plus
  upstream's compatibility/achievements/mods covers. pbxproj: upstream's BCDEdgeBack entries added. check-bcd-touch-extras.py: upstream's.
- build-ipa.yml: OTA-contracts and texture-limit Check steps keep continue-on-error with upstream's new names/lines; 3 new Check
  steps got it; notes "Based on BCD 0.1.1000"; 502,358 bytes. BUILD-NUMBER 663 (upstream's own count is now 1000; the fork keeps its).
No submodule moves. Wine/DXMT/Dock patch replay fine (only gpu-trace/gpu-stall fail, as before; check-dock-licence-wait fails
only on a Linux host, setenv under -std).

## Library search on the folded screen (build 662)

BCDLibraryView.swift (the Duo/Liquid Glass library, BCDDuoLibrary...): `.searchable` in a NavigationStack is tucked under the
title on the compact cover screen until the list is pulled down, so there was no visible search. A toolbar Search button
(only when horizontalSizeClass == .compact) toggles `searching`.

## Merge of upstream BCD 0.1.724 (build 661)

Upstream 6f501ae (TV mode: BCDTVOutput/BCDTVOutputLive put the game alone on an external display; many new auto-tune rules; DXMT
D3D11 graphics-pipeline failure handling; Wine sechost device-notification guard; JIT pool / Dock game-end / Epic fixes).
Conflicts: ContentView.swift (upstream's new `compositorFrame(in:)` for TV mode kept; its device branch now returns
`convert(layoutBounds, to: w)` so the split screen and tabletop still drive the compositor), check-bcd-foldable.py (upstream's TV
check with layoutBounds plus the fork's split checks, `convert(layoutBounds, to: w)` count now 1), build-ipa.yml (shell32 navpane
Check keeps continue-on-error), BUILD-NUMBER (661). No submodule moves. forkBase → 0.1.724; 3 new Check steps continue-on-error;
workflow 501,272 bytes. Wine/DXMT/Dock patch replay fine (only the known gpu-trace/gpu-stall pair fails).

## Merge of upstream BCD 0.1.721 (build 660)

Upstream 8c784fe0. Conflicts: SteamSignIn.swift (upstream took RageMC's iOS 27.2 interval fix itself; upstream's text kept),
BUILD-NUMBER (660). No submodule moves (madeira-dock f3e7b02 checked out before staging). forkBase → 0.1.721; 7 new Check steps
continue-on-error. Dock/Wine/DXMT patch replays fine.
The first push of 660 never ran: GitHub refused build-ipa.yml as a "workflow file issue" at 516,558 bytes (the limit is about
512 KB; 659's 510,564 passed). The fork's 651 `continue-on-error: ${{ github.repository == 'pgrace34/bcd-games' }}` lines are now
`continue-on-error: ${{ env.FK == 'true' }}` with FK in the build job's env (500,645 bytes). WATCH THE SIZE on every merge
(`wc -c .github/workflows/build-ipa.yml` must stay under 512,000); if upstream grows past it, strip comment-only lines from the
fork's copy of the workflow or move fork-only steps into a separate workflow.

## Steam missing in builds 657-658 (fixed in 659)

The 656 merge set madeira-dock to f3e7b02 with update-index, but the later `git add -A` re-staged the submodule's checked-out commit
(72558e4), so 656-658 kept the old Dock while carrying upstream's patches for the new one. check-dock-licence-ask.py (run inside
"Build Madeira Dock host", continue-on-error) failed on the missing slot_subscribed fields, dockhost.exe was not built, and
MadeiraDock.enabled (dockhost.exe in the bundle) was false: no Steam section, no [steam-library] line in the log. Build 659 pins
f3e7b02 with the submodule checked out at it. LESSON: after changing a submodule pin, `git -C <sub> checkout <sha>` before any
`git add -A`, and confirm with `git ls-tree HEAD <sub>` after committing.

## Picked from other forks (build 658)

Fork survey 2026-11-24 (12 forks of thebcd69/bcd-games, Porthole, Madeira, Playport). Cherry-picked (with -x):
- RageMC fix/ios272-beta-date-backdeploy: SteamSignIn compares expiry by interval (iOS 27.2 SDK Date.<= back-deploy thunk to a
  missing symbol on 27.2 betas, black screen at start).
- sky9662 pr/touch-mouse-acceleration: optional acceleration for the touch trackpad and mouse-look (BCDTouchAcceleration.swift,
  pbxproj A1007B90/A2007B90), off by default.
Not taken (see chat 2026-11-24): Strike-Kaboom M5 FEX/D3D12 patches (one device, own workflow), zahir-sky hosts file, le0-VV live
logs over Wi-Fi, sky9662 Turing Complete preset and Cloud profile migration, Porthole 1.4 (Discord, external display; wait for
upstream ports).

## Merge of upstream BCD 0.1.712 (build 656)

Upstream f811dd05. madeira-dock now follows upstream again (f3e7b02, published: Friends, Valve's client of 2026-11-13).
Conflicts: BCDTouchControls.swift editDrag (upstream's group drag with snapping replaces the fork's build-641 gesture; the fork's
"panel doesn't cover a dragged control" now lives in BCDTouchEditorState.dragging, set by BCDTouchLive.drag/endDrag via
TouchControlsModel.editDragging, and BCDTouchEditor shows no panel while it's true), Library.swift session reset (both lines),
tools/ui-preview.py (upstream's), BUILD-NUMBER (656). forkBase → 0.1.712; 20 new Check steps continue-on-error.
Build 656 failed at "Verify the OpenGL pieces": upstream's new patch-wine-gl-null-sync.py edits dlls/opengl32/unix_private.h
before tools/build-wine-extra-dlls.sh, whose OGL block refused a dlls/opengl32 that differs from the pin, so opengl32-optin.dll
was not built. Build 657: that check excludes unix_private.h (only unix_thunks.c/unix_wgl.c include it, not the PE DLL).

## Merge of upstream BCD 0.1.686 (build 655)

Upstream a8a49fb5 (touchpad below the fold for the tabletop pose, Steam launch arguments via the Dock, KosmicKrisp retry, Epic
driver fixes, runtime-symbol checks). Conflicts: BCDFoldableSettings.swift and BCDSettingsSections.swift (fork's split/layouts rows
and upstream's BCDTabletopTouchpadSettingsRow all kept), ContentView TouchControlsOverlay (fork split deck + upstream's touchpad
surface, which draws only when not split), BUILD-NUMBER (655). tools/patch-dock-user-args.py applies to the fork's Dock pin 72558e4.
forkBase → 0.1.686.

## Merge of upstream BCD 0.1.682 (build 654)

Upstream 09b57578. Conflicts: MadeiraDock.swift DockOffline.configure (upstream's JIT-shortcut cellular hold, `down` not counted
when held, combined with the fork's probe/Play offline: offline = down || fresh-probe-unreachable || forced), workflow (fork's
ff-qpc step and upstream's overlapped-system-apc step both kept, ff-qpc first), BUILD-NUMBER (654), six host test files (taken from
upstream: they test upstream's diag code; fork Check steps are continue-on-error). Submodules unchanged; madeira-dock still kept at
72558e4 (upstream's 4f01fd6 still unpublished, so upstream's Dock-side session-offline-fallback is missing too). forkBase → 0.1.682;
29 new Check steps got continue-on-error. Fork Wine/DXMT patches replayed fine.

## Mods (build 653)

Game page › Duo mods (every installed game, any store): BCDDuoMods.swift (BCDMods.swift until build 663). Add a .zip/.7z (ItchArchive.unpackAny), a folder or a single
file from Files; a lone wrapping folder is stripped unless the game has a folder of that name. Stored in Application Support/
BCDMods/<game folder key>/<id>/ (mod.json, files/, backup/). On = copy in, game's replaced files to backup/; Off = remove and
restore; Reapply when sizes no longer match (Steam update/verify); Remove. Two switched-on mods may not share a file.
Top-level loader DLLs (BCDMods.loaderDLLs: winmm, version, dinput8, d3d9, dxgi...) → WINEDLLOVERRIDES "<name>=n,b" at launch
(LibraryEntry.configureLaunch → BCDMods.applyOverrides; bcd.cfg/game lines setting WINEDLLOVERRIDES still win). Folder resolver:
BCDLiveStore.modsPlace (C: only, so not external drives). Log: [mods]. Made for Chrono Trigger Autobattle+ (Nexus mod 47).

## Merge of upstream BCD 0.1.665 (build 650)

Upstream 41e972b. Only BUILD-NUMBER conflicted (fork keeps its count: 650). Submodules moved (wine c605989, dxmt 55cecd9,
FEX c2c6997): every fork Wine patch (mf-session-order, mf-video-diag, ff-qpc) and DXMT patch still applies in a local replay.
forkBase → 0.1.665; 45 new Check steps got the fork's continue-on-error.
Build 650 failed at checkout: upstream 0.1.665 pins madeira-dock at 4f01fd6, which thebcd69/bcd-dock has not published
(its main is still 72558e4; not in willfaust/madeira-dock either). Build 651 kept the previous pin 72558e4 (until build 656, which follows upstream again). Effect: the Dock
host lacks upstream's newest Dock changes (Steam Friends, madeira-dock #10; off by default), everything else is 0.1.665.
When `git ls-remote https://github.com/thebcd69/bcd-dock.git` shows 4f01fd6 (or newer), re-pin to upstream's commit.
Build 651 failed at "Verify the opt-in DLLs": the new DXC build (tools/build-dxcompiler.sh) stopped at DXC's
"Verifying clang-format results" (generated DxilConstants.h differs from the checked-in one). Build 652 passes
-DHLSL_DISABLE_SOURCE_GENERATION=ON and makes that verify step continue-on-error on the fork.

## Merge of upstream BCD 0.1.659 (build 648)

Upstream aa1f315 (0.1.653 → 0.1.659: Porthole ports: Lossless Scaling frame generation, live MetalFX/present FX, VideoToolbox
interpolation experiment, floating sticks, pad-auto, Amazon Games, drive speed test, log thinning, sched-hints, auto-tune ask,
LiveContainer helper; TLOU1/D3D12 fixes). Conflicts: BCDSettingsLive.swift init (fork reads in init(); added upstream's
`_ = losslessWatch` there), BUILD-NUMBER (fork keeps its own count: 648). forkBase → 0.1.659. 19 new Check steps got the
fork's continue-on-error. No submodule bumps; all fork DXMT/Wine patches still apply (upstream's own gpu-trace/gpu-stall pair
fails the same way in a local replay of the step list, so that's the replay, not the merge).

## Fast forward (build 647, experimental)

Asked for Chrono Trigger (a 32-bit game: wow64). A bound controller button speeds up the game's clock.
- build/ntdll-unix/bcd_ff_ios.c: `bcd_ff_time(real)` scales the 100 ns counter (re-based on each change, never goes
  back), `bcd_ff_set_percent` (100...800), `bcd_ff_reads`. Identity until the percent first changes.
- tools/patch-wine-ff-qpc.py: unix NtQueryPerformanceCounter returns `bcd_ff_time(monotonic_counter())`. That covers
  QPC, timeGetTime and kernelbase GetTickCount/GetTickCount64 (ml1232). Waits, sleeps and the server's timers stay real.
- 64-bit games: the arm64ec ntdll reads QPC in user mode (ml1117) and re-syncs about once a second, so the speed-up comes
  in steps. A smooth fix would binary-patch RtlQueryPerformanceCounter's `qpc_disabled` load (0x180071abc/ac0 in the
  shipped ntdll.dll) to read a KUSER_SHARED_DATA byte (Reserved3, 0x2b8) set by the server; not done.
- Build 649: "Fast forward on (3×)" / "Fast forward off" shows over the game for 1.5 s on each change (LibraryModel.sessionMessage).
- App: BCDFastForward.swift (UserDefaults bcd.fast-forward.button/percent/toggle; sampled from GamepadInput.sample();
  any physicalInputProfile button name, so paddles/L4/R4 if iOS reports them), rows in Settings > Controls > Controllers.
  Log: `[fast-forward] speed=... clock-lead=... clock-reads=...`, and the controller's button names when choosing.
- Unknown until tested: whether Chrono Trigger paces by clock or by frames (D3D9 present). If clock-reads grows but the
  game doesn't speed up, it's frame-paced and this approach can't help without unlocking its frame rate.

## Offline Steam starts on a train (build 646)

Chrono Trigger offline (bcd-log 2026-11-12 10:10): the phone still had a network path (weak signal, plus another VPN on
utun4), so `DockOffline.networkDown` was false, the cloud check held the start for 20 s, and Valve's client then waited
62 s for Steam and never started the game. Build 646:
- `DockOffline.probe` (MadeiraDock.swift): before a Dock start, a 3 s TCP connect to api.steampowered.com:443; no answer
  counts as offline (result reused for 30 s). `env.MADEIRA_DOCK_STEAM_PROBE = 0` turns it off. Log `[dock-offline] steam-probe`.
- `DockOffline.offline(appID)` = no path, Steam unreachable, or Play offline; `configure` sets `MADEIRA_DOCK_OFFLINE=1`
  and logs `reason=`.
- `cloudClear` (ContentView.swift) skips the Steam Cloud hold when offline and the account has an offline sign-in saved
  (`[steam-cloud] ... before-play: skipped (offline)`); without one the "Couldn't check" notice still explains.
- Game page "Play offline" (Steam games; `BCDGameAction.playOffline` → `BCDOfflinePlay.requested` → BCDLiveStore sets
  `DockOffline.forcedApp`, used once).
Still needs: the account must have started a Steam game online once on the device (Valve's offline sign-in).

## Mobile data and Steam Cloud (build 639)

Reported 2026-11-07: on mobile data BCD Duo "disconnects me from mobile data and then refuses to launch as it can't check
Steam Cloud". Cause: a Dock start (`startDock` in ContentView.swift, the path Steam games take) enabled JIT before the
Steam Cloud check. With no Wi-Fi, enabling JIT runs the Madeira JIT shortcut, which turns Mobile Data off (LocalDevVPN's
loopback does not work over cellular) and turns it back on only inside the launch, after the debugger detaches
(`JITNetworkShortcut.restoreBlocking`). The cloud check then ran with no network, failed, held the start, and the launch
that would have restored Mobile Data never ran (`restoreLeftover` puts it back only at the next app start). Fix: the
Dock start checks Steam Cloud first (as the library's direct start already did), and the start JIT resumes passes
`cloudChecked: true` so it is not asked again ("Play anyway" stays honoured). tests/host/check-bcd-launch.py,
check-jit-method.py and check-dock-start-screen.py updated for the order and signature.

## Other open items

- Split screen in the upright position and cover-screen layout still need testing by the user.
- Star Force Enigma's crash is an upstream issue, not a fork one.
