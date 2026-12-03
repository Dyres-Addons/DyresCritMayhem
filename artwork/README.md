# Dyre's Crit Mayhem artwork

## Logo

Original vector artwork: a gold crit starburst with a bold exclamation mark,
bursting over a deep red blood splatter that drips below it, on the rich
dark-brown field and fine gold border the other Dyre's AddOns' logos share.
No font or external-image dependencies.

- `dyres-crit-mayhem-logo.svg`: editable, resolution-independent source.
- `dyres-crit-mayhem-logo.png`: 1024 x 1024 PNG master.
- `dyres-crit-mayhem-logo-512.png`: 512 x 512 PNG for square project images.

The PNGs are rendered from the SVG with headless Chrome, for example:

```sh
chrome --headless=new --hide-scrollbars --window-size=1024,1024 --force-device-scale-factor=0.5 --screenshot=dyres-crit-mayhem-logo-512.png dyres-crit-mayhem-logo.svg
```

## Splatters

`splatters-preview.png` shows the six splatter textures tinted Brutal red,
and `tame-preview.png` the Tame theme's butterflies, star, and sparkle in its
pastels, each on a light and a dark strip, for review (Textures/, made by
`scripts/build_splatters.py --preview`). Rebuild them whenever the textures
change. `fel-preview.png` shows Fel's smoke, embers, crack, and vignette in its
palette (the vignette stretched, as on screen). `naturalist-preview.png` shows
Naturalist's claw rakes and bite in blood red, its beetle, vine, silver firework,
and the white vignette tinted deep green.
`spellburst-preview.png` shows Spellburst's glows (two bursts, a mote, a
ring) tinted by school; in the client they are drawn as added light.
`motion-preview.png` shows frames of each moving effect: a star
turning, a butterfly fluttering, a sparkle twinkling, and a run growing
down from under a Brutal splat.

`school-textures-preview.png` shows the school looks' shared textures
(flame, ice shards, snowflake, pow, maple, oak, and birch leaves), and `style-matrix-preview.png`
every theme's look for each damage school (rows: Tame, Brutal, Spellburst
with and without the 18+ box, Fel, Naturalist, and Brutal in Cat or Bear form (its claws and bites); columns: physical, holy, fire, nature,
frost, shadow, arcane), rendered from Themes.lua by
`scripts/build_matrix_preview.py --lua <lua5.1>`.

Keep this directory out of the runtime release ZIP; the TOC uses a built-in
client icon (Ability_Rogue_Eviscerate).

## Screenshots

In-game captures by the author, in `screenshots/` (listing titles and
captions are in docs/CURSEFORGE_LISTING.md).

- `screenshots/brutal-blood-rat.png` (WoW: Forever, 2026-11-27; the main
  gallery image): Brutal at Total Mayhem, blood around a dead Rat and at the
  screen's edges, a fire glow on the character, no chat. It replaces
  `brutal-blood.png` in the listing.
- `screenshots/fel-theme.png` (WoW: Forever, 2026-11-27): Fel, a green ring
  on the character and purple splatter at the edges, the Rat dead.
- `screenshots/tame-theme.png` (WoW: Forever, 2026-11-27): Tame, stars,
  butterflies, and rainbows across the screen. It replaces
  `tame-butterflies.png` in the listing.
- `screenshots/brutal-blood-test.png` (WoW: Forever, 2026-11-27; extra):
  Brutal at Total Mayhem from `/dcm test`, red and purple splatter around a
  live Rat. Cropped above the chat (the DCM test lines) and Decursive, so
  the bottom strip with the action bars is gone.
- `screenshots/brutal-blood.png` (Classic Era, before 0.2.0): melee crits on
  Brutal. Replaced by `brutal-blood-rat.png`.
- `screenshots/tame-butterflies.png` (Classic Era, before 0.2.0): Tame's
  butterflies, stars, and sparkles. Replaced by `tame-theme.png`.

Retake a screenshot when the feature it shows changes visibly.

This artwork is covered by the repository's MIT License. Copyright (c) 2026
Dyre. Include the applicable license notice with distributed copies.
