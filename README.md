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
      <model>_player_model/   compiled models by nozb1

## Garry's Mod

Everything is picked inside Sleepware and downloaded by itself. There is nothing to install by hand.

### Players

| Model | Size | File |
|---|---|---|
| Evil Tung Sahur | 11 MB | `gmod/players/evil-sahur/evil-sahur.gma` |

### Weapons

The Evil Sahur AK goes on the AK-74 of CW 2.0 and the AK-47 of M9K. The others go on CW 2.0.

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

### Player models by nozb1

All the models of this table are made by **nozb1**, and shared here with his permission. All credit goes to him.
[Discord](https://discord.gg/Z8k6MzD4ZH) | [Steam](https://steamcommunity.com/id/nozb1/)

Copy the folder of a model to `game/csgo/characters/models/nozb1/`. The path must stay the same, the files refer to it.

| Model | Folder |
|---|---|
| Bombardino | `cs2/bombardino_player_model/` |
| Buzz | `cs2/buzz_player_model/` |
| Cheburashka | `cs2/cheburashka_player_model/` |
| Chibi Raphael | `cs2/chibi_raphael_player_model/` |
| Franklin | `cs2/franklin_player_model/` |
| Jeffrey Epstein | `cs2/jeffrey_epstein_player_model/` |
| Kermit | `cs2/kermit_player_model/` |
| Kuzya | `cs2/kuzya_player_model/` |
| Lada 2107 | `cs2/lada2107_player_model/` |
| LEGO pack (Batman, Darth Vader, Skeleton) | `cs2/lego_pack_player_model/` |
| Madagascar Monkey | `cs2/madagascar_monkey_player_model/` |
| McLown | `cs2/mclown_player_model/` |
| Patrick | `cs2/patrik_player_model/` |
| Putin | `cs2/putin_player_model/` |
| Roblox | `cs2/roblox9_player_model/` |
| Skeletons | `cs2/skeletons_player_model/` |
| Sleepy Mita | `cs2/sleepy_mita_player_model/` |
| SpongeBob | `cs2/spongebob_player_model/` |
| Squidward | `cs2/squidward_player_model/` |
| T-34 | `cs2/t34_player_model/` |
| Tralalero | `cs2/tralalero_player_model/` |
| T-Rex | `cs2/trex_noun_player_model/` |
| Trollface | `cs2/trollface_player_model/` |
| Tung Shakur | `cs2/tung_shakur_player_model/` |

### Recommended player models

These are not hosted here: get them from their author.

**Otakku**: Frieza, Vegeta.
[Steam](https://steamcommunity.com/id/Vmrekin/)

## Adding a model

1. Put the `.gma` and its picture in the right folder.
2. Add it at the end of `gmod/catalog.json` with a new `id`. An `id` never changes and is never used twice.
3. No file above 100 MB (limit of GitHub).
4. Sleepware only accepts files whose SHA-256 it knows: the module has to be updated too, also when a file changes.
