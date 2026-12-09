# Credits and licenses

Lantern Vale is original work. It contains no Nintendo names, art, audio or text.
Third-party material is listed here with its source and license.

<!-- --- FINAL-B --- -->
## The credits roll

The ending card rolls this block as written, one line at a time ("#" lines
are headings). The tables below are the full record of sources and licenses.

<!-- credits-roll:start -->
```text
# Cast
Wren, the lamplighter's apprentice
Elder Maro
Tamsin
Oswin the miller
Pell the trader
The Gloam Warden

# Game design, levels and code
The Lantern Vale makers

# Music
"Lantern Light", the road
"Emberwick", the village
"The Gloam Cistern", the deep
"The Warden", the fight
Composed and synthesised for Lantern Vale

# Sound
Original effects synthesised for Lantern Vale
Impact Sounds, RPG Audio and Interface Sounds by Kenney (CC0)

# Art
Wren and the villagers: Mini Characters 2.0 by Kenney (CC0)
Trees, rocks and flowers: Nature Kit 2.1 by Kenney (CC0)
Stalls, fences and banners: Fantasy Town Kit 2.0 by Kenney (CC0)
The Cistern, the Warden, the houses and shaders: original

# Made with
Godot Engine (MIT)
GUT by Butch Wesley and contributors (MIT)

# Thank you for playing
The beacon burns again.
```
<!-- credits-roll:end -->
<!-- --- end FINAL-B --- -->

## Code

| What | Where | Source | License |
|---|---|---|---|
| GUT 9.7.1 (Godot Unit Test) by Butch Wesley and contributors | `addons/gut/` | https://github.com/bitwes/Gut/releases/tag/v9.7.1 | MIT, full text in `addons/gut/LICENSE.md` |

## Art

| What | Where | Source | License |
|---|---|---|---|
| Wren, recoloured and renamed from "character-female-a" in Kenney's **Mini Characters 2.0** (model, rig and animations; M6: the small rod and cap baked onto each arm past the fist are removed so the fists are the hands) | `art/characters/wren/wren.glb`, built by `tools/make_wren.py` | https://kenney.nl/assets/mini-characters-1 (downloaded 2026-12-05; `License.txt` in the zip reads "License: (Creative Commons Zero, CC0) http://creativecommons.org/publicdomain/zero/1.0/") | CC0 1.0. Credit to Kenney (www.kenney.nl) is appreciated, not required. |
| Wren's palette texture, recoloured from the pack's `colormap.png` (mustard coat, teal scarf, dark topknot) | `art/characters/wren/wren_palette.png` | as above | CC0 1.0 |
<!-- --- ART --- -->
| ART (15.4): Wren's head baked at 85% and a hand bone added to each arm (the fists ride on them; the item-get hold stretches the sleeves) | `art/characters/wren/wren.glb`, built by `tools/make_wren.py` | as above | CC0 1.0 |
| ART (15.3): Elder Maro, Tamsin, Pell and Oswin, recoloured and renamed from "character-male-b", "character-female-c", "character-male-e" and "character-male-f" in Kenney's **Mini Characters 2.0** (models, rigs, animations), with their own palette textures | `art/characters/villagers/*.glb`, `*_palette.png`, built by `tools/make_villager.py` | https://kenney.nl/assets/mini-characters-1 (the same download as Wren; CC0 per its `License.txt`) | CC0 1.0 |
| ART (15.1, 15.2): the Gloam Cistern's stone, vaults, trim, props and water, and the billboard flames | `art/shaders/cistern_stone.gdshader`, `cistern_water.gdshader`, `flame.gdshader`, `world/dungeons/room_dressing.gd`, `art/fx/flame.gd` | Procedural: no textures or downloaded models | Original to this project |
<!-- --- end ART --- -->

| W6 OVERWORLD: trees, rocks, flowers, grass, crops, logs, stumps, mushrooms, moss, pots and the plank bridge's boards in the Vale | `art/kenney/nature/*.glb` | Kenney **Nature Kit** 2.1, https://kenney.nl/assets/nature-kit (downloaded 2026-12-06; `art/kenney/nature/License.txt`: "License: (Creative Commons Zero, CC0)") | CC0 1.0 |
| W6 OVERWORLD: Pell's market stall, fences, hedges, banners, the cart, lanterns, the windmill and stone pillars in Emberwick | `art/kenney/town/*.glb` | Kenney **Fantasy Town Kit** 2.0, https://kenney.nl/assets/fantasy-town-kit (downloaded 2026-12-06; `art/kenney/town/License.txt`: "License: (Creative Commons Zero, CC0)") | CC0 1.0 |

Shaders (`art/shaders/`), materials, level geometry and the icon are original to this project.
The Vale's houses, palisade, gate, well, Cistern facade, terrain and water (W6) are built from primitives and shaders original to this project.

## Audio

Built by `tools/make_sfx.sh` (cues are listed in `autoload/sfx.gd`).

| What | Where | Source | License |
|---|---|---|---|
| Impact sounds: punches (flesh hits), mining (the husk's clay armour), metal (shield blocks), wood (training dummy, husk slam), soft thuds, a light generic hit | `audio/kenney/impact*.ogg` | Kenney **Impact Sounds** 1.0, https://kenney.nl/assets/impact-sounds (downloaded 2026-12-05; `License.txt`: "License: (Creative Commons Zero, CC0)") | CC0 1.0 |
| Cloth rustles (dodges and rolls) | `audio/kenney/cloth1.ogg`, `cloth2.ogg` | Kenney **RPG Audio**, https://kenney.nl/assets/rpg-audio (downloaded 2026-12-05; `License.txt`: "License (Creative Commons Zero, CC0)") | CC0 1.0 |
| Lock on / let go sweeps, pickup pluck | `audio/kenney/maximize_006.ogg`, `minimize_006.ogg`, `pluck_002.ogg` | Kenney **Interface Sounds** 1.0, https://kenney.nl/assets/interface-sounds (downloaded 2026-12-05; `License.txt`: "License: (Creative Commons Zero, CC0)") | CC0 1.0 |
| Sword whooshes, telegraph chirp and groan, Wren's hurt and effort sounds, death puff | `audio/synth/*.ogg` | Synthesised with ffmpeg from noise and oscillators by `tools/make_sfx.sh` | Original to this project |
| M5 props and doors: chest creak, door open, coin jingle (small items), lock click, plate latch, grab rustle | `audio/kenney/creak1.ogg`, `doorOpen_1.ogg`, `handleCoins.ogg`, `metalClick.ogg`, `metalLatch.ogg`, `cloth3.ogg` | Kenney **RPG Audio**, as above | CC0 1.0 |
| M5 impacts: shutter drop, "locked" knock, block landing, wall break crunch, key-turn clunk | `audio/kenney/impactPlate_heavy_000.ogg`, `impactMetal_light_000.ogg`, `impactSoft_heavy_002.ogg`, `impactMining_003.ogg`, `impactMetal_heavy_001.ogg` | Kenney **Impact Sounds** 1.0, as above | CC0 1.0 |
| M5 menus and dialogue: next-line and menu ticks, menu confirm, dialogue open | `audio/kenney/tick_001.ogg`, `tick_002.ogg`, `confirmation_002.ogg`, `select_002.ogg` | Kenney **Interface Sounds** 1.0, as above | CC0 1.0 |
| M5 synth cues: secret chime (rising E-G#-B-E bells), item fanfare, room-clear chime, game-over phrase, block scrape and reset grind, wall grind, shutter rise, dialogue blip, chest-appear shimmer | `audio/synth/secret.ogg`, `fanfare.ogg`, `room_clear.ogg`, `game_over.ogg`, `block_scrape.ogg`, `block_reset.ogg`, `wall_grind.ogg`, `shutter_open.ogg`, `dialogue_blip.ogg`, `chest_appear.ogg` | Synthesised with ffmpeg by `tools/make_sfx.sh` | Original to this project |
| M5 mixed cues: key unlock (Kenney `metalClick` + `impactMetal_heavy_001`), wall break (noise + Kenney `impactMining_003`) | `audio/synth/key_unlock.ogg`, `wall_break.ogg` | Mixed by `tools/make_sfx.sh` from the CC0 files above | CC0 1.0 sources; the mix is original to this project |

### M6 world audio (7.x)

| What | Where | Source | License |
|---|---|---|---|
| Enemy death "fwump" | `audio/synth/enemy_die.ogg` | Synthesised with ffmpeg by `tools/make_world_audio.sh` | Original to this project |
| Footsteps (stone x4, grass x4), landing thud, low-health heartbeat, lock-on chime, let-go note, target-switch tick | `audio/synth/step_stone_*.ogg`, `step_grass_*.ogg`, `land.ogg`, `heartbeat.ogg`, `lock_on.ogg`, `lock_off.ogg`, `lock_switch.ogg` | Synthesised with ffmpeg by `tools/make_world_audio.sh` | Original to this project |
| Clay hits (x2) and husk footfalls | `audio/synth/hit_clay_1.ogg`, `hit_clay_2.ogg`, `husk_step.ogg` | Synthesised with ffmpeg by `tools/make_world_audio.sh` | Original to this project |
| Cleared-room stone thunk and air release | `audio/synth/room_clear_stone.ogg` | Synthesised with ffmpeg by `tools/make_world_audio.sh` | Original to this project |
| Music: "Lantern Light" exploration loop and its battle layer; dungeon and overworld ambience loops | `audio/music/explore.ogg`, `battle.ogg`, `amb_dungeon.ogg`, `amb_overworld.ogg` | Composed and synthesised (oscillators, Karplus-Strong plucks, noise) by `tools/make_music.py` | Original to this project |

<!-- --- W5 DUNGEON --- -->
### W5 lantern and Gloam Cistern audio (8.x)

| What | Where | Source | License |
|---|---|---|---|
| Lantern burst, hood and unhood, hang on a hook; bramble burn, brazier lighting; gloomwing screech and dive; gloam forming; pit fall | `audio/synth/lantern_burst.ogg`, `lantern_hood.ogg`, `lantern_unhood.ogg`, `lantern_hang.ogg`, `bramble_burn.ogg`, `brazier_light.ogg`, `gloomwing_screech.ogg`, `gloomwing_dive.ogg`, `gloam_form.ogg`, `pit_fall.ogg` | Synthesised with ffmpeg from noise and oscillators by `tools/make_lantern_audio.sh` | Original to this project |

The Gloam Cistern's geometry, gloam shader, water shader, lantern, hooks,
braziers, brambles and gloomwing are built in code from primitives and the
project's existing materials. There is no new third-party art.
<!-- --- end W5 DUNGEON --- -->
<!-- --- W7a BOSS --- -->
### W7a Gloam Warden audio (10.x)

| What | Where | Source | License |
|---|---|---|---|
| The Warden: whiff, growl, claw, inhale and breath, roar, charge wind-up and charge, pillar slam and wall thud, hook swipe, death, rise, dissolve; the portal opening and warp | `audio/synth/warden_*.ogg`, `portal_open.ogg`, `portal_warp.ogg` | Synthesised with ffmpeg from noise and oscillators by `tools/make_boss_audio.sh` | Original to this project |
| Boss door seal, pedestal rise | reuses `audio/kenney/impactPlate_heavy_000.ogg` and `audio/synth/wall_grind.ogg` | as listed above | CC0 1.0 / original |
| Music: the boss sting, the fight loop and its synced phase-two layer (D minor, 112 BPM) | `audio/music/boss_sting.ogg`, `boss.ogg`, `boss_p2.ogg` | Composed and synthesised by `tools/make_boss_music.py` with the `tools/make_music.py` helpers | Original to this project |

The Warden, its arena props, the prizes and the portal are built in code from
primitives and an original shader (`actors/enemies/warden/warden.gdshader`).
There is no new third-party art.
<!-- --- end W7a BOSS --- -->
### W6 overworld audio (9.x)

| What | Where | Source | License |
|---|---|---|---|
| Music: the Emberwick village motif (the "Lantern Light" tune on plucks and a soft flute, in step with the explore loop) | `audio/music/village.ogg` | Composed and synthesised by `tools/make_music.py` (`python3 tools/make_music.py village`) | Original to this project |

<!-- --- W7b INTEGRATE --- -->
### W7b ending audio (11.x)

| What | Where | Source | License |
|---|---|---|---|
| Beacon ignite (a falling thump, a fire roar, crackles), the villagers' cheer (voiced "hey-ay!" calls and hand claps), the ending sting (a plucked D-major run up to bells over a warm pad) | `audio/synth/beacon_ignite.ogg`, `villagers_cheer.ogg`, `ending_sting.ogg` | Synthesised in pure Python (oscillators, filtered noise, Karplus-Strong plucks, formant filters; no samples) by `tools/make_ending_audio.py`, encoded with ffmpeg | Original to this project |

The beacon, the ending card, the gloam path and bridge pieces and the
bramble's motes are built in code from primitives and the project's existing
materials. There is no new third-party art.
<!-- --- end W7b INTEGRATE --- -->

<!-- --- FINAL-B --- -->
### FINAL-B world and content audio (13.x)

| What | Where | Source | License |
|---|---|---|---|
| The draft whistle (narrow band-passed noise and a faint wavering sine; plays when the lantern's flame starts to lean) | `audio/synth/draft_whistle.ogg` | Synthesised with ffmpeg by `tools/make_draft_audio.sh` | Original to this project |
| Music: "The Gloam Cistern" (D minor, 66 BPM: low pad, slow bass, harp drips), its warm lantern layer (flute melody, upper pad, harp) and its battle layer (toms, muted ostinato, bowed fifths), all 16 bars in step | `audio/music/cistern.ogg`, `cistern_light.ogg`, `cistern_battle.ogg` | Composed and synthesised by `tools/make_music.py` (`python3 tools/make_music.py cistern`) | Original to this project |
<!-- --- end FINAL-B --- -->
