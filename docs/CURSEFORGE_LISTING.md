# CurseForge listing

Copy-ready text for the CurseForge project form. Keep it aligned with README.md
and the tested clients; do not advertise clients or versions that have not been
tested. CurseForge project 1764318.

## Project fields

| Field | Value |
| --- | --- |
| Name | Dyre's Crit Mayhem |
| Class | Addons |
| Main category | Combat. Keep it identical to the TOC `## Category`, which groups the AddOn in the in-game AddOn list. |
| Additional categories | Audio & Video (CurseForge allows up to 4; unrelated ones can send the project back for changes). |
| Author shown | Dyre, set through the CurseForge account's username |
| License | MIT License |
| Logo | artwork/dyres-crit-mayhem-logo.png (1024 x 1024) |
| Source | https://github.com/Dyres-Addons/DyresCritMayhem |
| Issues | https://github.com/Dyres-Addons/DyresCritMayhem/issues |
| Donation | Ko-fi, https://ko-fi.com/dyre_janelle (the project's Donation field) |
| Relations | Required dependencies: Dyre's Toolkit (`dyres-toolkit`) and Dyre's Sounds (`dyres-sounds`). Each upload sets them (`RELATIONS` in scripts/publish_curseforge.py); the project's Default Relations should list the same two. |
| Game versions | Each upload: Classic Era 1.15.9 and WoW: Forever (scripts/publish_curseforge.py). Not Anniversary: the TOC does not list its Interface, and it is not tested there. |

## Summary

Blood on the mob you hit and splatter on your screen when you crit, or pastel butterflies if you prefer. For WoW: Forever and Classic Era.

## Screenshots

Upload the PNG files in the project's Images (Media) tab, each with its title
and caption. CurseForge's support pages state no format for these images
(only the logo must be a PNG), so use the PNGs. The older `brutal-blood.png` and
`tame-butterflies.png` (Classic Era, before 0.2.0) are replaced; remove them
from the project's gallery.

| File | Title | Caption |
| --- | --- | --- |
| artwork/screenshots/brutal-blood-rat.png | Brutal | Crits on the Brutal theme (18+) splatter blood across your screen, some of it running down. The Intensity slider sets how much you get. |
| artwork/screenshots/fel-theme.png | Fel | Fel (18+) turns your crits to dark blood, purple, and fel green. |
| artwork/screenshots/tame-theme.png | Tame | The Tame theme, for everyone: stars, butterflies, and rainbows float across your screen on your crits. |
| artwork/screenshots/brutal-blood-test.png | Total Mayhem | At Total Mayhem, Brutal crits cover your screen, here in red blood and the black and purple of shadow crits. |

## Description

Paste this with the description editor in Markdown mode. Pasted into the rich
text editor, the headings, bullets, and bold show as raw, escaped markdown.

Per-file changelogs need no manual text: each CI upload uses the version's
`CHANGELOG.md` section, through `release-notes.md`.

```markdown
In Classic, a crit is a slightly bigger number floating over the mob, and that's about it. I wanted my crits to look and sound like something actually happened, so I made Dyre's Crit Mayhem. Every hit you land now shows on the mob, and every crit adds a crunch and puts something more, visual, on your screen. You pick the theme and how much of it you see, and it keeps your personal records so you know when you just landed your biggest crit yet.

A new character starts on Tame at Low, so you won't see any gore until you turn it on. The None theme turns every effect off, and DCM never touches your volume or sound settings.

### Themes
- **Tame** is the default. Little pastel butterflies, stars, sparkles, and rainbows float away with light chimes, and there's never any blood.
- **Brutal** brings heavy impacts, bone crunches, a squelch, and blood splatter that drips and runs down your screen at the higher settings. In Cat or Bear form, and for a Hunter's pet, melee crits turn into claw scratches and bites.
- **Spellburst**, **Fel**, and **Naturalist** are styles of Brutal that restyle your own damage. Damage on you and other people's damage keep Brutal's look.
- **Spellburst** is for casters and healers. Every crit adds a glow in your spell's school color, and your spell hits are brighter and bigger.
- **Fel** turns every school to dark blood, purple, and fel green, with cracks creeping out from the wounds. Holy goes dark too, so your Paladin becomes a shadowknight.
- **Naturalist** is for Druids. Melee crits mix claw scratches, bites, and splatter, nature crits throw leaves, and crit heals sprout vines. Tick its box if you want the claws only in Cat and Bear form.
- Brutal and its three styles stay locked until you tick I'm 18 or over. You only tick it once for your whole account.

### Hit effects on the mob
- **Hit effects on enemies** shows every hit that does damage on the mob, damage over time included, in that school's look. It follows the mob as it moves.
- Physical hits spray blood, frost throws snow and ice, fire rains flames, arcane and nature throw sparks, shadow puffs smoke, and holy sparkles gold. Heals show green plus signs.
- A normal hit lands at one of three spots down the mob's body. A crit fills all three and adds a big burst in the middle, so you can tell a crit at a glance.
- The effects scale with distance. A mob next to you gets big ones, and a mob 30 yards away gets small ones.
- The game doesn't let AddOns draw on the mob itself, so DCM draws on its nameplate. Turn on enemy nameplates with V. Tame has no hit effects yet.
- **Hit effects on you** does the same over your character when you get hit or healed.
- Hits on other players, guards, and your friendly target can show too. The Others' crits setting controls them.

### Crits on your screen
- Each damage school has its own look. On Brutal, fire chars the blood and adds embers, frost freezes it with an ice shard, and shadow turns it to black ichor.
- Tame uses cartoon looks instead, like a pow, little flames, snowflakes, and autumn leaves. Tick **Random Effects** if you'd rather have Tame's stars, butterflies, and sparkles on every crit.
- The splatter sits under your action bars and unit frames, and your own crits never land in the middle of the screen, so you can always see your target.
- Your own crits count by default. You can add your pet's crits, crits on you, and crit heals.
- Crits on you splatter the edges of your screen. Crit heals rise as soft light in your theme's style, never blood.
- **Others' crits** adds anyone's crit on your target or on nearby enemies. DCM shows fewer of them, so a raid stays readable.

### Intensity
- **Intensity** has four steps: Low, Medium, High, and Total Mayhem. Each step adds more effects, makes them bigger, and keeps them on screen longer, from about 2.5 seconds at Low to 12 at Total Mayhem.
- **Stays on screen** sets that time anywhere from 25% to 300%, and it shows you the seconds.
- With an 18+ theme, the intensity also raises the game's own violence level for more blood on hit models. Pick None or Tame, or clear the 18+ box, and you get your own level back. It's the only game setting DCM changes.

### Sounds
- Each theme has two or three sounds for a crit, a new record, and an extra. DCM picks one at random each time, so you rarely hear the same one twice in a row.
- Brutal has gore slices and wet splats, Tame has kisses and shimmers, and Spellburst has magic chimes. Fel has a heartbeat and a demon growl, and Naturalist has growls and roars.
- Don't like one? Pick your own sound for any of them, and Reset sounds to theme puts the theme's sounds back.
- The sounds come from Dyre's Sounds. Without it, you still get every effect.

### Personal records on Classic Era
- DCM keeps every ability's highest hit and highest crit on each character, for you and your pet. Heals count too if you turn them on.
- A new record shows in your chat. You can also announce it in party or guild, or show a pop on screen that you can move.
- A new crit record hits harder, with a bigger sound and more blood.
- Type `/dcm` to open your records, and click a heading to sort by ability, highest hit, or highest crit.

### One profile for all of Dyre's AddOns
With Dyre's Toolkit 2.10.0 or newer, your Crit Mayhem settings are part of your Dyre's Toolkit profile. You can copy them from another character, or export and import them, on the Toolkit's settings page. A change applies right away with no reload, and your records stay with each character.

### Commands
- `/dcm` opens your records. On WoW: Forever it opens the settings, and `/dcm options` opens the settings on every client.
- `/dcm test` plays a crit at your intensity, in a different school each time. `/dcm test fire` plays only fire, and frost, arcane, shadow, nature, holy, physical, and heal work the same way. Target a mob first to see the hit on it.
- `/dcm unlock`, `/dcm lock`, and `/dcm reset` place the record pop. `/dcm resetrecords` starts your records over, and it asks you first.
- `/critmayhem` does the same as `/dcm`, in case another AddOn already uses `/dcm`.

### What you need
- Dyre's Toolkit 2.0 or newer is required, and Dyre's Sounds plays the sounds. The CurseForge app installs both for you.
- You'll find the settings under Options, AddOns, Dyre's AddOns, Crit Mayhem.
- To hide the login message, turn off Welcome messages at login on the Dyre's AddOns page. That needs Dyre's Toolkit 2.14.0 or newer, and you'll still see any error messages.

### Compatibility
- On WoW Classic Era, everything works.
- On WoW: Forever, every effect and sound works. The game hides how much each hit does from AddOns, so DCM can't keep records there. The record settings are greyed out, and their tooltip tells you why.
- In a group on Forever, the game doesn't tell AddOns whose crit it was, so crits on your target and nearby enemies play as others' crits.

Let me know what you think!

Dyre's AddOns are free. If you enjoy them, you can support them on Ko-fi:

[![Buy Me a Coffee at ko-fi.com](https://raw.githubusercontent.com/Dyres-Addons/DyresToolkit/main/artwork/kofi-button.png)](https://ko-fi.com/dyre_janelle)

Source, issues, and license (MIT): https://github.com/Dyres-Addons/DyresCritMayhem
```
