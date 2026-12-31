# HSRMaps

Game data for **Honkai: Star Rail** as plain JSON: characters, Light Cones, relics, items, enemies, game modes and more, in four languages. It powers [hsr.fortoffans.com](https://hsr.fortoffans.com).

No API key and no server, just fetch the file you need.

## Quick start

```
https://raw.githubusercontent.com/FortOfFans/HSRMaps/master/{lang}/{file}.json
```

```js
const base = 'https://raw.githubusercontent.com/FortOfFans/HSRMaps/master';

const characters = await fetch(`${base}/en/avatar.json`).then((r) => r.json());
console.log(characters['1005'].name); // Kafka

// Only one character? This file is much smaller.
const kafka = await fetch(`${base}/en/avatars/1005.json`).then((r) => r.json());
```

Most files are objects with the in-game ID as the key.

**Languages:** `en` English · `de` German · `jp` Japanese · `chs` Simplified Chinese

A few files exist only in `en`: `elements`, `status`, `rogue`, `rogueAbilities`, `rogueDlcDice` and `blessingsBuffs`.

## Files per language

### Characters

| File | Content |
| --- | --- |
| `avatar.json` | All characters with stats, skills, traces, Eidolons and materials |
| `avatars/{id}.json` | The same for a single character |
| `avatarInfo.json` | Faction, how to obtain, in-game recommendations |
| `avatarSkill.json` | Skills with their values per level |
| `avatarRank.json` | Eidolons |
| `avatartree.json` | Traces |
| `avatarEnhanced.json` | Enhanced versions of older characters |
| `servant.json`, `servantSkill.json`, `servantByAvatar.json` | Memosprites, their skills, and who summons them |
| `avatarIcon.json` | Profile pictures |

### Equipment and items

| File | Content |
| --- | --- |
| `weapons.json` | Light Cones |
| `relicset.json` | Relic and Planar Ornament sets with their bonuses |
| `relics.json` | Single relic pieces |
| `relicMainStats.json`, `relicSubStats.json` | Main stat and substat values |
| `items.json` | Items and materials |

### Enemies and game modes

| File | Content |
| --- | --- |
| `monsterIndex.json` | Enemy list without skills, good for overviews |
| `monster/{id}.json` | One enemy with all details |
| `monster.json` | All enemies in one file (about 12 MB) |
| `monsterScaling.json` | Enemy stat scaling by level |
| `endgame/` | `moc` Memory of Chaos, `pf` Pure Fiction, `as` Apocalyptic Shadow, `peak` Anomaly Arbitration |
| `blessings.json`, `curio.json`, `div_curio.json`, `equations.json`, `occurrences.json` | Simulated and Divergent Universe |
| `modes/`, `currencywars/` | Details for single game modes |

### Helpers

| File | Content |
| --- | --- |
| `types.json`, `elements.json`, `stats.json` | Names and icons for Paths, elements and stats |
| `status.json` | Buffs and debuffs |
| `small/` | Name, description and icon only, for search and previews |

## Files for all languages

| File | Content |
| --- | --- |
| `meta.json` | Build guides from the FortOfFans team: Light Cones, relics, stats, teams. One list per character, because some have several builds |
| `versions/live.json` | Current game version |
| `versions/vX.Y.Z-IDs.json` | All IDs that existed in that version. Compare two files to see what a patch added |
| `versions/new.json` | What is new in the current version |
| `kits/index.json` | Characters whose kit is different in the beta, with the versions to compare |
| `kits/{id}.json` | All versions of that kit, live and beta. The live files above stay on the released kit |

Files ending in `Pre.json` or `Promo.json` and the other files in the root folder are helper data and can change at any time.

## Good to know

**Paths and elements use the internal names:**

| In the data | In the game |
| --- | --- |
| `Warrior` | Destruction |
| `Rogue` | The Hunt |
| `Mage` | Erudition |
| `Shaman` | Harmony |
| `Warlock` | Nihility |
| `Knight` | Preservation |
| `Priest` | Abundance |
| `Memory` | Remembrance |
| `Elation`, `Finality` | same name |
| `Thunder` | Lightning |

**Rarity:** `SuperRare` 5★ · `VeryRare` 4★ · `Rare` 3★ · `NotNormal` 2★ · `Normal` 1★

**Values in descriptions:** `#1[i]` stands for the first number in `params`, `#2[i]` for the second, and so on. `[i]` means no decimals, `[f1]` one decimal. If a `%` follows, multiply by 100: `#2[i]%` with `0.24` becomes `24%`.

**Beta content** has `"beta": true` and a `betaVersion`. It can still change before release, so filter it out if you only want live data.

**Images** are in [FortOfFans/HSR](https://github.com/FortOfFans/HSR). Put the `icon` path behind this address:

```
https://raw.githubusercontent.com/FortOfFans/HSR/main/{icon}
```

Most images also exist as `.webp`, which is smaller. Beta images can be missing.

## Updates

The game data is generated automatically and `Updated.txt` shows when that last happened. Please don't edit those files by hand, the next run overwrites them. `meta.json` is maintained by hand in our editor.

Found a mistake? [Open an issue](https://github.com/FortOfFans/HSRMaps/issues).

## Disclaimer

This is an unofficial fan project and not affiliated with HoYoverse. Honkai: Star Rail and all game content belong to HoYoverse.
