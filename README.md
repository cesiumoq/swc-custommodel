# Modèles Sleepware

Un dossier par jeu, puis par type, puis par objet :

    gmod/                     Garry's Mod (Source 1)
      catalog.json            liste des modèles
      players/<modèle>/       un .gma et une image
      weapons/<arme>/         un .gma et une image par modèle
    cs2/                      Counter-Strike 2 (Source 2)
      players/<modèle>/
        game/                 fichiers compilés
        content/              fichiers à ouvrir dans les outils du jeu

## Garry's Mod

Les modèles se choisissent dans Sleepware, il n'y a rien à installer à la main.

### Joueurs

| Modèle | Taille | Fichier |
|---|---|---|
| Evil Tung Sahur | 11 Mo | `gmod/players/evil-sahur/evil-sahur.gma` |

### Armes

L'AK Evil Sahur va sur l'AK-74 de CW 2.0 et l'AK-47 de M9K, les autres sur CW 2.0.

| Arme | Modèle | Taille | Fichier |
|---|---|---|---|
| AK74 | Unicorn | 23 Mo | `gmod/weapons/ak74/unicorn.gma` |
| AR15 | Couteau | 18 Mo | `gmod/weapons/ar15/couteau.gma` |
| AR15 | Demon | 66 Mo | `gmod/weapons/ar15/demon.gma` |
| FAMAS | Dracula | 28 Mo | `gmod/weapons/famas/dracula.gma` |
| G36C | Glitch | 7 Mo | `gmod/weapons/g36c/glitch.gma` |
| M82 | Futuriste | 56 Mo | `gmod/weapons/m82/futuriste.gma` |
| M82 | Redline | 6 Mo | `gmod/weapons/m82/redline.gma` |
| VSS | Bleu | 22 Mo | `gmod/weapons/vss/bleu.gma` |
| VSS | Rouge | 20 Mo | `gmod/weapons/vss/rouge.gma` |
| AK | Evil Sahur | 13 Mo | `gmod/weapons/evil-ak/evil-ak.gma` |

## Counter-Strike 2

Evil Tung Sahur, compilé avec les outils du jeu, avec deux animations (`idle`, `roar`).
Copier le contenu de `game` dans `game/csgo_addons/<addon>`, et celui de `content` dans `content/csgo_addons/<addon>`.

## Ajouter un modèle

1. Mettre le `.gma` et l'image dans le bon dossier.
2. L'ajouter à la fin de `gmod/catalog.json`, avec un nouvel `id`. Un `id` ne change jamais et ne sert pas deux fois.
3. Pas plus de 100 Mo par fichier (limite de GitHub).
4. Sleepware n'accepte que les fichiers dont il connaît l'empreinte SHA-256 : elle doit aussi être ajoutée dans le module.
