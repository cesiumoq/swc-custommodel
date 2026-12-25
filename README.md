# Sleepware models

One folder per game, then per type, then per item:

    gmod/                     Garry's Mod (Source 1)
      catalog.json            list of the models
      players/<model>/        a .gma and a picture
      weapons/<weapon>/       a .gma and a picture for each model
      emotes/                 sounds of the emotes
    cs2/                      Counter-Strike 2 (Source 2)
      players/<model>/
        game/                 compiled files
        content/              files to open in the tools of the game
      game/csgo/              compiled models by nozb1 and Otakku with their materials, same paths as in the game

## Garry's Mod

Everything is picked inside Sleepware and downloaded by itself. There is nothing to install by hand.

### Players

| Model | Size | File |
|---|---|---|
| Evil Tung Sahur | 11 MB | `gmod/players/evil-sahur/evil-sahur.gma` |

### Weapons

The Evil Sahur AK goes on the AK-74 of CW 2.0 and the AK-47 of M9K. The bat replaces the crowbar, the knives and the fists. The others go on CW 2.0.

| Weapon | Model | Size | File |
|---|---|---|---|
| AK74 | Unicorn | 23 MB | `gmod/weapons/ak74/unicorn.gma` |
| AR15 | Couteau | 18 MB | `gmod/weapons/ar15/couteau.gma` |
| AR15 | Demon | 66 MB | `gmod/weapons/ar15/demon.gma` |
| FAMAS | Dracula | 28 MB | `gmod/weapons/famas/dracula.gma` |
| G36C | Glitch | 7 MB | `gmod/weapons/g36c/glitch.gma` |
| M82 | Futuriste | 56 MB | `gmod/weapons/m82/futuriste.gma` |
| M82 | Redline | 6 MB | `gmod/weapons/m82/redline.gma` |
| VSS | Bleu | 22 MB | `gmod/weapons/vss/bleu.gma` |
| VSS | Rouge | 20 MB | `gmod/weapons/vss/rouge.gma` |
| AK | Evil Sahur | 13 MB | `gmod/weapons/evil-ak/evil-ak.gma` |
| Bat | Tung Sahur | 9 MB | `gmod/weapons/tung-bat/tung-bat.gma` |

### Emotes

- `best-mates_output.mp3`
- `default-dance_output.mp3`
- `electro-shuffle_output.mp3`
- `floss_output.mp3`
- `griddy_output.mp3`
- `hype_output.mp3`
- `orange-justice_output.mp3`
- `takethel_output.mp3`
- `tungsahur_output.mp3`

## Counter-Strike 2

Evil Tung Sahur, compiled with the tools of the game, with two animations (`idle`, `roar`).
Copy what is inside `game` to `game/csgo_addons/<addon>`, and what is inside `content` to `content/csgo_addons/<addon>`.

### Tung Sahur bat

A wooden bat that takes the place of a knife. There is one file for each knife, so that the bat follows its animations.
Copy `cs2/game` into `Counter-Strike Global Offensive`.

Path to use: `weapons/sleepware/bat/bat_<knife>.vmdl`, where `<knife>` is one of: `bayonet`, `bowie`, `canis`, `cord`, `css`, `default_ct`, `default_t`, `falchion`, `flip`, `gut`, `kukri`, `m9`, `navaja`, `outdoor`, `skeleton`, `stiletto`, `tactical`, `ursus`.

### Player models by nozb1

All the models of this table are made by **nozb1**, and shared here with his permission. All credit goes to him.
[Discord](https://discord.gg/Z8k6MzD4ZH) | [Steam](https://steamcommunity.com/id/nozb1/)

The folders are the ones of the game: copy `cs2/game` into `Counter-Strike Global Offensive`.
The paths must stay the same, the files refer to them. To take only one model, copy its folder from
`game/csgo/characters/models/nozb1/`, and `game/csgo/materials` too.

Path to use in a plugin or a config: `characters/models/nozb1/<folder>/<model>.vmdl`, without the `_c` of the file.

| Model | Folder |
|---|---|
| Bombardino | `characters/models/nozb1/bombardino_player_model/` |
| Buzz | `characters/models/nozb1/buzz_player_model/` |
| Cheburashka | `characters/models/nozb1/cheburashka_player_model/` |
| Chibi Raphael | `characters/models/nozb1/chibi_raphael_player_model/` |
| Franklin | `characters/models/nozb1/franklin_player_model/` |
| Jeffrey Epstein | `characters/models/nozb1/jeffrey_epstein_player_model/` |
| Kermit | `characters/models/nozb1/kermit_player_model/` |
| Kuzya | `characters/models/nozb1/kuzya_player_model/` |
| Lada 2107 | `characters/models/nozb1/lada2107_player_model/` |
| LEGO pack (Batman, Darth Vader, Skeleton) | `characters/models/nozb1/lego_pack_player_model/` |
| Madagascar Monkey | `characters/models/nozb1/madagascar_monkey_player_model/` |
| McLown | `characters/models/nozb1/mclown_player_model/` |
| Patrick | `characters/models/nozb1/patrik_player_model/` |
| Putin | `characters/models/nozb1/putin_player_model/` |
| Roblox | `characters/models/nozb1/roblox9_player_model/` |
| Skeletons | `characters/models/nozb1/skeletons_player_model/` |
| Sleepy Mita | `characters/models/nozb1/sleepy_mita_player_model/` |
| SpongeBob | `characters/models/nozb1/spongebob_player_model/` |
| Squidward | `characters/models/nozb1/squidward_player_model/` |
| T-34 | `characters/models/nozb1/t34_player_model/` |
| Tralalero | `characters/models/nozb1/tralalero_player_model/` |
| T-Rex | `characters/models/nozb1/trex_noun_player_model/` |
| Trollface | `characters/models/nozb1/trollface_player_model/` |
| Tung Shakur | `characters/models/nozb1/tung_shakur_player_model/` |

### Player models by Otakku

Made by **Otakku**, and shared here with his permission. All credit goes to him.
[Steam](https://steamcommunity.com/id/Vmrekin/)

Same installation: copy `cs2/game` into `Counter-Strike Global Offensive`.

| Model | Folder |
|---|---|
| Frieza | `characters/models/otakku/frieza_playermodel/` |
| Vegeta | `characters/models/otakku/vegeta_ssj_envolved/` |

## Adding a model

1. Put the `.gma` and its picture in the right folder.
2. Add it at the end of `gmod/catalog.json` with a new `id`. An `id` never changes and is never used twice.
3. No file above 100 MB (limit of GitHub).
4. Sleepware only accepts files whose SHA-256 it knows: the module has to be updated too, also when a file changes.
