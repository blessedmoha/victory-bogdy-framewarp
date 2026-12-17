# VIctory Bogdy v2.4.0: Reflex 2 Frame Warp with DLSS frame generation

Patches for [VIctory Bogdy](https://git.gtahub.st/ByBogdy/victory-bogdy) v2.4.0 (GPL-3.0), and the cause of its
"GPU device removed" crash on NVIDIA when Frame Warp runs together with DLSS frame generation.

Unofficial, made on 2026-12-17, not affiliated with VIctory Bogdy or [VODKA](https://github.com/skuza-oss/vodka).
This repository holds only the patches: no engine source, no shaders, no game files.

## The crash and its fix (no rebuild needed)

On an RTX 40-series card, V2.4.0 lost its Direct3D device (`0x887A0005`) 1 to 5 minutes after Frame Warp started
whenever generated frames were warped too (`BOGDY_FRAME_WARP_WITH_FG=1`, `BOGDY_FRAME_WARP_FG_FIELD=1`). It happened at
2x, 4x and 6x, with and without the frame generation unlocker, with no driver reset in Windows' event log and nothing
in DRED.

The cause was not the Frame Warp code. It was the NVIDIA driver profile: the engine's "shader heap" setting
(`0x001ABC0F`, bit `0x40000000`) was not set for `victory-amd.exe`. Writing it needs administrator rights, so the
attempt at each start fails with status -137 and only a warning is logged.

**Fix: run this once as administrator, in the engine's folder:**

```
victory-amd.exe nvprofile
```

(The package's `configure.cmd` does the same.) Results with the stock V2.4.0 engine afterwards:

| Setup | Result |
|---|---|
| Frame Warp + DLSS frame generation 4x (unlocker), setting applied | played about 9 minutes and closed normally, no device removal (one session) |
| Same at 6x, setting applied | one session ended after about 3 minutes: access violation inside the NVIDIA driver (`nvwgf2umx.dll`), reached from the DLSS-G present thread through the unlocker |
| Any multiplier, setting missing | device removed within 1 to 5 minutes (10 sessions: 7 with the stock engine, 3 with patched builds) |

Use 4x with Frame Warp.

With the stock engine, Frame Warp under frame generation needs these switches in the environment (for example in
`scripts\ENV_AMD.ps1`) and `frame_warp = on` in `settings.ini`:

```
BOGDY_FRAME_WARP=1
BOGDY_FRAME_WARP_WITH_FG=1
BOGDY_FRAME_WARP_FG_FIELD=1
BOGDY_FRAME_WARP_ORBIT=0
BOGDY_FRAME_WARP_PITCH=0
BOGDY_FRAME_WARP_EDGE_PAD=96
BOGDY_FRAME_WARP_MAX_DEG=1.9
```

## The patches

1. **`0001` Frame Warp from VODKA v0.7.6.** V2.4.0 carries VODKA v0.7.3's `framewarp.rs`. This replaces it and its
   camera tests with v0.7.6's (`larp` renamed to `bogdy`) and adapts the overlay rows. With `frame_warp = on`, Frame
   Warp then runs with DLSS frame generation by default (distortion field, 96 px mirrored edges, 1.9 degrees of
   reach), so the switches above are no longer needed. The NGX backend is made when a frame is first warped.
2. **`0002` Launcher switch for the frame generation unlocker.** `scripts/ENV_AMD.ps1` turned the launcher's
   `MFG_UNLOCKER=1` into `BOGDY_MFG_UNLOCKER=1`, which the engine reads as a DLL path (load failed, os error 126). It
   becomes the path of `mfg\winmm.dll` when that file is there.

### Apply and build

```
git clone --branch v2.4.0 https://git.gtahub.st/ByBogdy/victory-bogdy.git
cd victory-bogdy
git am ../victory-bogdy-framewarp/patches/*.patch
set RUSTFLAGS=-C target-cpu=x86-64-v3
cargo build --profile amd --locked -p bogdy
```

Needs the toolchain pinned in `rust-toolchain.toml` (Rust 1.98.1), the MSVC build tools and the Windows SDK (for
`dxc.exe`). The result is `target\amd\bogdy.exe`, which takes the place of `victory-amd.exe`.

### Status

- The patches apply cleanly to the v2.4.0 tag and the result builds.
- Patch `0001` ran in game: the NGX backend starts and frames are warped under DLSS frame generation.
- It does not fix the crash by itself: a build with it lost its device like the stock engine while the driver setting
  was missing.
- Not yet re-tested in long sessions with the driver setting applied. The results in the table are from the stock
  engine.

## Licence

GPL-3.0, as VIctory Bogdy and VODKA (see `LICENSE`). Patch `0001` is VODKA's code, by its authors.
