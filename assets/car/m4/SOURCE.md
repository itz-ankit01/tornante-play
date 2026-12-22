# BMW M4 Competition: source of the model

| | |
|---|---|
| Title | M4_G82_TND (Assetto Corsa car folder `as_bmw_m4_g82_manual`, model `bmw_m4_g82.kn5`) |
| Author | Aaron_Kingston (as written in the folder's `ui/ui_car.json`, version 1.0.2) |
| Source | https://archive.org/details/as_bmw_m4_g82_manual_20260504 |
| File | https://archive.org/download/as_bmw_m4_g82_manual_20260504/as_bmw_m4_g82_manual.zip (sha256 `1511d0b98eb8686fae6a28d608188925617b8921f5ce95d15b576bfed4aa2bf8`) |
| Licence tag as found | none stated |

## Changes

Made by `scripts/car-m4/adapt_m4.py` (fetch the archive with `scripts/car-m4/fetch-m4.mjs` first):

- Converted from the simulator's `.kn5` format to glTF; turned into the game's frame (+X forward, +Y up, +Z right, origin on the ground under mid-wheelbase) and scaled by 1.0147 so the wheelbase is 2.857 m.
- Regrouped into the game's nodes: `body`, `canopy_glass`, `cockpit` with `steering_wheel`, `cockpit_camera`, `wheel_FL/FR/RL/RR`, `brake_FL/FR/RL/RR`.
- Wheels scaled to the real 19 inch front and 20 inch rear sizes; brake discs centred on the axles (they sat about 12 mm above them) and scaled with their calipers to 400 mm front and 380 mm rear; the tyres replaced by generated ones in the real sizes (275/35 R19, 285/30 R20); tracks set to 1.593 m front and 1.570 m rear.
- The edges of the wheel arches and their liners eased outwards (by at most 12 mm) where the tyres would touch them at full suspension travel.
- The inner faces of the painted body (door jambs, the returns of the panel edges, the backs of the bumpers: the faces the model's own shading map blacks out) given a matt black material instead of paint, so the shut lines read dark.
- Removed: the engine under the bonnet, the low-detail cockpit and steering wheel, the inner glass shell, the unlit twins of the tail lamps and of the lit instrument panels, the warning-lamp and gauge overlays the simulator draws at run time, and the airbag lettering.
- Number plates: the original registration replaced by our own plate (TORNANTE), front and rear.
- Brand marks moved to their own parts (`logo_*`, `badge_*`); the round emblem redrawn as sharp artwork and the lettering artwork enlarged and re-edged.
- The two number-plate holders reduced to about a seventh of their triangles.
- A small screen added in the instrument cluster for the game's live speed and gear display.
- Materials renamed to the game's library names; the model's shading maps and artwork converted to JPEG and PNG and embedded; the paint set to a deep metallic green, the seat leather to brown with cream stitching in place of yellow, the calipers to gold.
