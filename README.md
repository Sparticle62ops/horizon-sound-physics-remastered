# Sound Physics Remastered (Horizon Rust port)

A Rust port of [Sound Physics Remastered](https://github.com/henkelmax/Sound-Physics-Remastered) (henkelmax, GPL-3.0-only) for the Horizon client. Port repo: `Sparticle62ops/horizon-sound-physics-remastered`; master copy in `horizon-modport/ports/sound-physics-remastered`.

## Status
- Slice 1: the pure sound physics (per-block sound materials, direct-path occlusion raymarching, distance falloff, raytraced reverb estimation). 10/10 tests, run from the package.
- Nothing calls the physics yet: Horizon's native mod API has no sound playback hook (horizon-rust/horizon #10444), so players see no effect; the client glue (slice 2) lands with that surface.
- World access for the raymarcher rides world snapshots (horizon-rust/horizon #10152).

## Notes
- This slice is a behavioral port of the physics math; it predates the campaign's exact-1:1 policy, and a 1:1 translation of upstream's physics classes is queued.
- Pinned to Horizon f00125f61f794aaa3d4e950d301f353b35b6ee3d and horizon-mixins e59da9094f0c2fdda6c627fe9eff22dec6a906f0.

## Licence
Upstream Sound Physics Remastered is GPL-3.0-only, Copyright (c) henkelmax. This port carries the upstream license and credit (see LICENSE).
