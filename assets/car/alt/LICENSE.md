# Alternative car: licence and attribution

`strada-car-alt.glb` is an adaptation of a third-party model. It is **not CC0**: it is CC BY 4.0, so the
credit line below has to ship wherever the car ships (credits screen, README or store page).

> The project rule in `CLAUDE.md` is "Assets: CC0 or MIT only". This car is outside that rule. It is here as an
> option for the owner to judge; it is not referenced by the game, the asset manifest or `LICENSES.md`.

## Credit line (required)

"Selva Hypercar concept by Max Hordin 2019" by Max Hordin (https://sketchfab.com/maxhordin), licensed under
CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/). Modified.

## Source

| | |
|---|---|
| Title | Selva Hypercar concept by Max Hordin 2019 |
| Author | Max Hordin (designer; original concept, not a manufacturer's car) |
| Page | https://sketchfab.com/3d-models/selva-hypercar-concept-by-max-hordin-2019-e426a6e57b364b3fa6c29775c72cac05 |
| Licence | Creative Commons Attribution 4.0 International (CC BY 4.0): https://creativecommons.org/licenses/by/4.0/legalcode |
| Downloaded from | https://huggingface.co/datasets/allenai/objaverse/resolve/main/glbs/000-147/e426a6e57b364b3fa6c29775c72cac05.glb (Objaverse 1.0 mirror of the Sketchfab glb; no login) |
| File | `src/selva-hypercar-concept.glb`, 37 689 904 bytes, sha256 `3ed8af35f62ede6ab99987f50b69bef867d62c732021592df813d6dba465ef2e` |

## Licence evidence (recorded 2026-12-21, see `src/licence-evidence.json`)

1. Metadata embedded in the downloaded glb (`asset.extras`, written by Sketchfab's exporter):
   `"author": "Max Hordin (https://sketchfab.com/maxhordin)"`,
   `"license": "CC-BY-4.0 (http://creativecommons.org/licenses/by/4.0/)"`,
   `"source": "https://sketchfab.com/3d-models/selva-hypercar-concept-by-max-hordin-2019-e426a6e57b364b3fa6c29775c72cac05"`,
   `"title": "Selva Hypercar concept by Max Hordin 2019"`.
2. Sketchfab Data API, `https://api.sketchfab.com/v3/models/e426a6e57b364b3fa6c29775c72cac05`:
   `license.label = "CC Attribution"`, `license.slug = "by"`,
   `license.requirements = "Author must be credited. Commercial use is allowed."`,
   `license.url = "http://creativecommons.org/licenses/by/4.0/"`, `isDownloadable = true`.
3. Objaverse 1.0 annotation for the same uid (`metadata/000-147.json.gz`): `"license": "by"`.

## Changes made (scripts/car-alt/adapt_alt.py)

- Re-oriented and scaled to the game frame (+X forward, +Y up, +Z right, metres, origin on the ground under
  mid-wheelbase): uniform scale 1.027 (wheelbase 2.75 m); body narrowed by 0.5 % at the front axle to 1.9 % at the
  rear axle (both tracks 1.70 m; the source's rear track is wider); pitched 0.35 deg; body 8 mm higher on its wheels.
- Front wheels straightened (the source is posed with steering lock); wheels split into `wheel_FL/FR/RL/RR`
  with hub pivots; front and rear wheels brought to one tyre radius (0.36 m; the source front tyres are smaller).
- Tyres replaced by generated ones (grooves, shoulders, sidewall ridges, no lettering).
- Calipers separated into `brake_FL/FR/RL/RR`; steering wheel straightened and re-pivoted on the game's column axis.
- Removed: the number plate, its screws and lamps; the designer's "MH" emblems (nose, tail, wheel centres,
  steering-wheel pad, centre console) and the "HORDIN" caliper lettering (covered by a blank pad). The tail
  emblem's pocket is closed flush; the wheel nuts and the steering-wheel pad got plain faces.
- Recoloured: deep racing-green paint, satin bronze-gold wheels, tan leather. Materials renamed to the game
  contract. Texture coordinates dropped (the source has no textures).
- Meshes reduced from about 1.26 M to about 0.44 M triangles; face winding corrected and back faces added where
  a single sheet is seen from both sides; active-aero animation dropped.

## Provenance note

Two tiny parts of the source (the number-plate screws, about 140 vertices) carry a material named
`Bugatti_ChironRewardGold_2016LicensePlateDefaultA_Material.001`, which suggests the designer borrowed that
plate hardware from a game asset. Those parts, the plate and the plate lamps are deleted and are not in
`strada-car-alt.glb`. The source tyres, whose origin cannot be shown either way, are replaced by generated ones.
Everything else carries ordinary modelling names and is taken as the designer's own work under the licence above.

## Files in `src/`

`src/` holds the untouched download for reproducibility. It is 38 MB and is copied into `dist/` by the build
like everything under `public/`: move it out of `public/` (or delete it; `scripts/car-alt/fetch-alt.mjs`
restores it) before publishing a build.
