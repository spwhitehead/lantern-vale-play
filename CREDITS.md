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
Hollin the smith
Wenna of Reedmere
The Gloam Warden
The Kiln Sentinel

# Game design, levels and code
The Lantern Vale makers

# Music
"Lantern Light", the road
"Emberwick", the village
"The Gloam Cistern", the deep
"The Warden", the fight
"Still Water", the marsh
"The Old Kiln", the forge
Composed and synthesised for Lantern Vale

# Sound
Original effects synthesised for Lantern Vale
Impact Sounds, RPG Audio and Interface Sounds by Kenney (CC0)

# Art
Wren and the villagers: Mini Characters 2.0 by Kenney (CC0)
Trees, rocks and flowers: Nature Kit 2.1 by Kenney (CC0)
Stalls, fences and banners: Fantasy Town Kit 2.0 by Kenney (CC0)
The Cistern, the Warden, the houses and shaders: original
Reedmere, the Old Kiln and the Sentinel: original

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

<!-- --- X2 REEDMERE --- -->
| X2 REEDMERE (17.x): Wenna the hermit, recoloured and renamed from "character-female-d" in Kenney's **Mini Characters 2.0** (model, rig, animations), with her own palette texture (silver hair, moss shawl, linen, slate skirt) | `art/characters/villagers/wenna.glb`, `wenna_palette.png`, built by `tools/make_wenna.py` (with `tools/make_villager.py`) | https://kenney.nl/assets/mini-characters-1 (the same download as Wren; CC0 per its `License.txt`) | CC0 1.0 |
| X2 REEDMERE: pines, broadleaf trees, rocks, lilies, stumps, logs and grass round the marsh, and the boulders at the tunnel mouths and the Kiln | `art/kenney/nature/*.glb` (already in the project) | Kenney **Nature Kit** 2.1, as above | CC0 1.0 |
| X2 REEDMERE: Reedmere's terrain, water, mist, reeds and thorn-reeds, boardwalks, stilt hut, watchtower, ferry piers, Kiln facade and tunnel mouths | `world/overworld/reedmere/*.gd`, `*.gdshader` | Procedural: built in code from primitives and original shaders | Original to this project |
<!-- --- end X2 REEDMERE --- -->
| X6 KILN (21.10): the Kiln Sentinel's art pass: the kiln-brick golem's blocks, iron bands, rivets, grate, flues and rubble, its brick, soot, crack and furnace shading, and its flue smoke, embers and slam shockwave | `actors/enemies/sentinel/sentinel_mesher.gd`, `sentinel_art.gd`, `sentinel_body.gdshader` | Procedural: built in code (SurfaceTool) and an original shader; no textures or downloaded models | Original to this project |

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

<!-- --- X2 REEDMERE --- -->
### X2 Reedmere audio (17.x)

| What | Where | Source | License |
|---|---|---|---|
| Music: "Still Water", Reedmere's loop (the explore loop's chords and length, so the battle layer stays in step: a misty pad, harp drops, a bowed drone, a low flute tune) | `audio/music/reedmere.ogg` | Composed and synthesised by `tools/make_reedmere_audio.py` with the `tools/make_music.py` helpers | Original to this project |
| Marsh ambience (lapping water, insects, frogs, a far heron) and the gloam nest's sting | `audio/music/amb_marsh.ogg`, `nest_sting.ogg` | Synthesised by `tools/make_reedmere_audio.py` (oscillators, filtered noise; no samples) | Original to this project |
<!-- --- end X2 REEDMERE --- -->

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

<!-- --- X1 ARSENAL --- -->
### X1 ARSENAL audio and props (16.x)

| What | Where | Source | License |
|---|---|---|---|
| Thorn Sling draw creak and twang, seed tink, sling-target bell ring and stone-eye opening | `audio/synth/sling_draw.ogg`, `sling_twang.ogg`, `seed_tink.ogg`, `bell_ring.ogg`, `eye_open.ogg` | Synthesised with ffmpeg from noise and oscillators by `tools/make_arsenal_audio.sh` | Original to this project |

The Thorn Sling, thornseed pouch, sling-target bell and eye switch are built in
code from primitives. Liftable rocks reuse the Kenney Nature Kit
`rock_smallA` model already credited above. There is no new third-party art.
<!-- --- end X1 ARSENAL --- -->

<!-- --- X3 LIVING --- -->
### X3 living Vale audio (18.x)

| What | Where | Source | License |
|---|---|---|---|
| Day ambience (birdsong: whistled sweeps, trills and a far two-note call over a faint breeze) and night ambience (three crickets, double-croak frogs, a low hush), 20 s seamless loops | `audio/music/amb_day.ogg`, `amb_night.ogg` | Synthesised in pure Python (oscillators, gated tones, formant-filtered pulse trains, filtered noise; no samples) by `tools/make_living_audio.py`, encoded with ffmpeg | Original to this project |

The critters, the gloam wisps, the gate torches, the stall's closed cloth and
sign, and the lamp halos are built in code from primitives and original
shaders (`art/shaders/critter_*.gdshader`, `gloam_wisp.gdshader`). There is
no new third-party art.
<!-- --- end X3 LIVING --- -->

<!-- --- X4 PODS HOOK --- -->
### X4 pods and hook audio and props (19.x)

| What | Where | Source | License |
|---|---|---|---|
| Cinder pod lighting pop and hiss, fuse tick, blast; Tether Hook chain rattle, ring clank, bite knock and reel ratchet | `audio/synth/pod_light.ogg`, `fuse_tick.ogg`, `pod_blast.ogg`, `hook_fire.ogg`, `hook_clank.ogg`, `hook_bite.ogg`, `hook_reel.ogg` | Synthesised with ffmpeg from noise and oscillators by `tools/make_pods_hook_audio.sh` | Original to this project |

The cinder pods, pod plants, blast flash, Tether Hook, chain, ring reticle
and the cleft cave's walls are built in code from primitives. The cave's
rocks reuse the Kenney Nature Kit rock models already credited above. There
is no new third-party art.
<!-- --- end X4 PODS HOOK --- -->

<!-- --- X5 SECRETS --- -->
### X5 secrets and Lost Embers (20.x)

| What | Where | Source | License |
|---|---|---|---|
| Hollin the smith, recoloured and renamed from "character-male-d" in Kenney's **Mini Characters 2.0** (model, rig, animations), with his own palette texture (leather apron, linen shirt, auburn hair, soot-dark trousers) | `art/characters/villagers/hollin.glb`, `hollin_palette.png`, built by `tools/make_hollin.py` (with `tools/make_villager.py`) | https://kenney.nl/assets/mini-characters-1 (the same download as Wren; CC0 per its `License.txt`) | CC0 1.0 |
| A Lost Ember's hum (a 2 s seamless loop), the belfry's three bells and the wrong-bell clunk, the perfect guard's ting, the healing spring's chime, the forge's hammer clang, the Emberbrand's fire ring, the gloam spitter's spit and the gloom bolt's burst | `audio/synth/ember_hum.ogg`, `bell_high.ogg`, `bell_mid.ogg`, `bell_low.ogg`, `bell_clunk.ogg`, `guard_ting.ogg`, `spring_chime.ogg`, `forge_clang.ogg`, `fire_ring.ogg`, `gloom_spit.ogg`, `gloom_pop.ogg` | Synthesised by `tools/make_secrets_audio.py` (pure Python oscillators, inharmonic bell partials and filtered noise; no samples), encoded with ffmpeg | Original to this project |
| The forge, the belfry and its bells, the moon stones, the wisp hollow's stump, the gorge eye's slab, the pot ring, the spring outcrop and grotto, the hanging cage and gibbet, the fallen drum, the storehouse, the rock stack, the well grotto's column, the Lost Embers, the Emberbrand, the Mirror Shield, the fire ring and the gloam spitter | `world/secrets/*.gd`, `actors/hero/hero_upgrades.gd`, `fire_ring.gd`, `actors/enemies/spitter/*.gd` | Built in code from primitives; Kenney Nature Kit rocks and moss already credited above | Original to this project / CC0 1.0 |

There is no new third-party art beyond Hollin's recoloured figure.
<!-- --- end X5 SECRETS --- -->

<!-- --- X6 KILN --- -->
### X6 the Old Kiln (21.x)

| What | Where | Source | License |
|---|---|---|---|
| Music: "The Old Kiln" (the explore loop's chords and length: a dark bowed drone, a low pad, an anvil ring on the downbeats, bellows toms, falling spark plucks) | `audio/music/kiln.ogg` | Composed and synthesised by `tools/make_kiln_audio.py` with the `tools/make_music.py` helpers | Original to this project |
| Kiln ambience (a banked fire's roar, coals ticking and cracking, the creak of hot brick) | `audio/music/amb_kiln.ogg` | Synthesised by `tools/make_kiln_audio.py` (filtered noise, oscillators; no samples) | Original to this project |
| The Kiln's rooms, the Kiln Sentinel, ember beds, the brass plate and its gate, the counterweight, the Kiln door's cracked bricks, the Big Pod Satchel and the Big Seed Pouch | `world/dungeons/kiln/`, `actors/enemies/sentinel/`, `interactables/cracked_wall.gd`, `interactables/item_visual.gd`; rooms generated by `tools/make_kiln.py` | Built in code from primitives and the project's own shaders and materials | Original to this project |

There is no new third-party art. The Sentinel's fight reuses existing sound
cues (the Warden's growl, roar and slam, the wall break, the hook's clank).
<!-- --- end X6 KILN --- -->
