# v1.2.3
December 23, 2026

**General changes**:
- Thick Club now doubles Alolan Marowak's Attack stat

**FireRed changes**:
- Fix evolution stones not working until the player has received the Pokédex
- Fix summary screen move info UI with Accelerator

**Tracker extension changes**:
- Fix colour contrast of Gen 6+ Pokémon sprites. They now have pure black outlines to be consistent with Gen 1-5 and to stand out against the off-black default colour scheme of the Tracker. Especially several Pokémon from Sword/Shield were suffering from this.

# v1.2.2
November 7, 2026

**General changes**:
- Add a new key item: Accelerator
  - You will start the game with the Accelerator in your bag. It functions as a toggle to make the game run at double speed, in a similar vein to the Gen IV 60 FPS patches.
  - Some scenes, such as the title screen, end credits, and Berry Blender mini-game are not affected by the Accelerator.
  - Note: There are known issues with the Accelerator. Namely, is known to cause lag spikes in some NPC-heavy areas of the overworld, especially when overworld weather is active. It is also known to cause damage taken from the last move to often not get recorded by the Tracker.
- Random Battle BGM
  - This can be found in the in-game options menu, with the available options being "Default", "Contextual Random" and "Pure Random". This is set to "Contextual Random" by default.
  - "Contextual Random" sets wild battles to only play wild battle themes, bosses to only play boss battle themes, etc.
  - "Pure Random" gives each battle a completely random battle theme, regardless of context.
  - The random music pool currently includes 102 tracks from Pokémon Ruby/Sapphire/Emerald, FireRed/LeafGreen, Diamond/Pearl/Platinum, HeartGold/SoulSilver, Black/White, Black 2/White 2, Pokémon Mystery Dungeon: Explorers of Sky, and recreations of music from Pokémon Colosseum.
  - Wild battles will not change music over the course of a run, only Trainer battles will have different music each battle.
- Update Shiftry, Deoxys-Defense and Mega Garchomp Z sprites
- Update Dazzling Gleam and Moonblast animation
- Fix Safari Zone step counter not displaying all digits
- Fix Sweet Scent showing a glitch Pokémon or Egg sprite when used in the overworld in Classic HM mode
- Improved version mismatch error handling
- Improved debug mode handling
  - Toggleable flags such as "Encounters OFF" turn green/red immediately when enabled/disabled.

**FireRed changes**:
- Added every Eeveelution to the PC in Bill's Sea Cottage
- Moved the old man in Viridian City one tile to the left
- Fix a softlock during the post-game cutscene where Professor Oak upgrades the Pokédex after showing 60 Pokémon registered as caught.

**Emerald changes**:
- Add Safari Zone step counter
- Fix Emerald's infamous broken RNG

**Randomizer changes**:
- Fix Mega Zygarde not copying base Zygarde's movesets

**Tracker extension changes**:
- Fix Shadow Sneak displaying as non-contact

# v1.2.1
June 29, 2026

**General changes**:
- Fix a bug that causes glitch Pokémon to appear in the wild while Surfing if your lead Pokémon has the Static Ability.

**FireRed changes**:
- Fix a bug that may corrupt your Trainer name or ID (resulting in Pokémon becoming disobedient and gaining boosted Exp) when using Fly from the HM menu in Modern mode after having opened the party menu at least once with no one in the party knowing Fly.

**Emerald changes**:
- Remove the nurse NPC in Petalburg Woods in favour of adding nurse NPCs in Route 104 South and Route 116.
  - This reflects the new update to DrMaple's [Faster Emerald](https://github.com/DrMaple/Faster-Emerald/releases/tag/1.3.2) patch

# v1.2.0
June 21, 2026

One of this update's defining features, which warrants a minor release in v1.2.0, is the addition of the newest Mega Evolutions introduced in Pokémon Legends: Z-A and the Mega Dimension DLC, as well as the rework of the HM system. This allows access to previously inaccessible moves, like Surf and Fly, in an IronMON run. This update also aims to be more approachable to those who want to play non-IronMON challenges, such as Nuzlocke or Soul Link. Additionally, there are several other small factors that can make the experience more enjoyable, such as NPC Trainers using Shiny Pokémon. This is the final minor release before I begin to implement current gen moves, Abilities, and mechanics.

**General changes**:
- Add new species
  - All new Mega Evolutions introduced in Pokémon Legends: Z-A and the Mega Dimension DLC
    - Raichu-X, Raichu-Y, Clefable-M, Victreebel-M, Starmie-M, Dragonite-M, Meganium-M, Feraligatr-M, Skarmory-M, Chimecho-M, Absol-Z, Staraptor-M, Garchomp-Z, Lucario-Z, Froslass-M, Heatran-M, Darkrai-M, Emboar-M, Excadrill-M, Scolipede-M, Scrafty-M, Eelektross-M, Chandelure-M, Golurk-M, Chesnaught-M, Delphox-M, Greninja-M, Pyroar-M, Floette-M, Meowstic-M, Meowstic-F-M*, Malamar-M, Barbaracle-M, Dragalge-M, Hawlucha-M, Zygarde-M, Crabominable-M, Golisopod-M, Drampa-M, Magearna-M, Zeraora-M, Falinks-M, Scovillain-M, Glimmora-M, Tatsugiri-M, Baxcalibur-M
      - *Female Mega Meowstic has the same sprites as Male Mega Meowstic, but they have different moves.
  - Yellow/White Plumage Squawkabilly and Green/Blue Plumage Squawkabilly are now separate species (see below).
<details>
  <summary>Updated species (Click to expand)</summary>

- Updated species
  - All Mega Evolutions and Primal Reversions
    - All Mega Evolutions and Primal Reversions are forced to have the same movesets and HP stats as their base forms.
  - Pikachu
    - Removed Pikachu-C from randomizer pool.
    - Removed Pikachu-P from randomizer pool.
  - Eevee
    - Removed Eevee-P from randomizer pool.
  - Pichu
    - Removed Pichu-S from randomizer pool.
  - Castform
    - Removed Castform-F, Castform-W and Castform-I from randomizer pool unless Abilities are randomized.
    - All Castform forms are forced to have the same stats, movesets and Abilities.
  - Deoxys
    - Deoxys can now change form (see below).
    - All Deoxys forms are forced to have the same types, Abilities and HP stats.
  - Burmy
    - Burmy now changes its form based on the terrain it last battled in.
    - Burmy-S and Burmy-T can no longer be found in the wild, as static encounters, as starters, or via evolution.
    - Any form of Burmy can no longer evolve into any form of Wormadam.
    - Trainers can still use Burmy-S and Burmy-T.
    - Burmy-S and Burmy-T are forced to have the same stats, movesets, Abilities and types as Plant Cloak Burmy. This ensures the forms are mostly cosmetic bar their evolutions.
  - Wormadam
    - Wormadam-S and Wormadam-T are forced to have the same Abilities as Plant Cloak Wormadam.
  - Cherrim
    - Removed Cherrim-S from randomizer pool.
    - Cherrim-S stats reverted to base Cherrim stats
  - Rotom
    - Rotom can now change form (see below).
    - All Rotom forms are forced to have the same Abilities, movesets and HP stats as base Rotom.
    - All Rotom appliance forms are forced to have the same stats as Rotom-H.
  - Dialga and Palkia
    - Dialga-O and Palkia-O are forced to have the same movesets, abilities and HP stats as their base forms.
  - Giratina
    - Giratina-O is forced to have the same movesets, types and HP stat as Altered Forme Giratina.
  - Shaymin
    - Shaymin can now change form.
      - Shaymin will become Shaymin-S when the Gracidea (see below) is used on it and Shaymin is not frozen.
      - Shaymin-S will revert to Land Forme Shaymin if it is frozen in battle, or withdrawn from the PC or daycare.
    - Shaymin-S can no longer be found in the wild, as static encounters, as starters, or by evolution.
    - Trainers can still use Shaymin-S.
    - Shaymin-S is forced to have the same HP stat as Land Forme Shaymin.
  - Basculin
    - All Basculin forms are forced to have the same stats.
    - Blue-Striped Basculin is forced to have the same moveset as Red-Striped Basculin.
  - Tornadus, Thundurus, Landorus, Enamorus
    - Their Therian Formes are forced to have the same movesets, types and HP stats as their Incarnate Formes.
  - Kyurem
    - Kyurem-B and Kyurem-W are forced to have the same HP stats as base Kyurem.
  - Keldeo
    - Keldeo will now only appear in its Resolute Forme if it knows Secret Sword (which I haven't implemented yet).
  - Meloetta
    - Meloetta-P is forced to have the same Abilities, movesets and HP stat as Aria Forme Meloetta.
  - Greninja
    - Greninja-A is forced to have the same movesets and HP stat as base Greninja.
  - Floette
    - Floette-E is forced to have the same Abilities as base Floette.
  - Meowstic
    - Meowstic-F and Meowstic-F-M are forced to have the same types and stats as Male Meowstic and Male Mega Meowstic respectively.
    - Meowstic-F-M is forced to have the same Abilities as Male Mega Meowstic.
  - Aegislash
    - Aegislash-B is forced to have the same types, Abilities, movesets and HP stat as Shield Forme Aegislash.
  - Pumpkaboo and Gourgeist
    - All Pumpkaboo and Gourgeist forms are forced to have the same types, Abilities and movesets as their Medium Variety forms.
    - Any form of Pumpkaboo can no longer evolve into any form of Gourgeist.
  - Zygarde
    - All Zygarde forms are forced to have the same movesets. 10% Forme Zygarde is forced to have the same Abilities as 50% Forme Zygarde.
  - Hoopa
    - Hoopa can now change form.
      - Hoopa will become Hoopa-U when the Prison Bottle (see below) is used on it.
      - Hoopa-U will revert to Hoopa Confined if it is withdrawn from the PC or daycare, or the Prison Bottle is used on it again.
    - Hoopa-U can no longer be found in the wild, as static encounters, as starters, or by evolution.
    - Trainers can still use Hoopa-U.
    - Hoopa-U is forced to have the same Abilities and HP stat as Hoopa Confined.
  - Oricorio
    - All Oricorio forms are forced to have the same Abilities, movesets and stats.
  - Wishiwashi
    - Wishiwashi-S is forced to have the same types, Abilities, movesets and HP stat as Solo Form Wishiwashi.
  - Minior
    - Minior-C is forced to have the same types, Abilities, movesets and HP stat as Meteor Form Minior.
  - Necrozma
    - All Necrozma forms are forced to have the same movesets and HP stats. Dusk Mane and Dawn Wings Necrozma are forced to have the same Abilities as base Necrozma.
  - Toxtricity
    - Toxtricity-L is forced to have the same types and stats as Amped Form Toxtricity.
  - Eiscue
    - Eiscue-N is forced to have the same types, Abilities, movesets and HP stat as Ice Face Eiscue.
  - Indeedee
    - Indeedee-F is forced to have the same types as Male Indeedee.
  - Morpeko
    - Removed Morpeko-H from randomizer pool.
  - Zacian and Zamazenta
    - Zacian-C and Zamazenta-C are forced to have the same Abilities, movesets and HP stats as their Hero of Many Battles forms.
  - Eternatus
    - Eternatus-E is forced to have the same types, Abilities and movesets as base Eternatus.
  - Urshifu
    - Urshifu-R is forced to have the same Abilities and stats as Single Strike Style Urshifu.
  - Basculegion
    - Basculegion-F is forced to have the same types, Abilities and movesets as Male Basculegion.
  - Oinkologne
    - Oinkologne-F is forced to have the same types as Male Oinkologne.
  - Squawkabilly
    - Green/Blue Plumage Squawkabilly and Yellow/White Plumage Squawkabilly have been separated as different species.
    - Yellow/White Plumage Squawkabilly is forced to have the same type, movesets and stats as Green/Blue Plumage Squawkabilly.
  - Palafin
    - Palafin-H is forced to have the same types, Abilities, movesets and HP stat as Zero Form Palafin.
  - Gimmighoul
    - Gimmighoul-R is forced to have the same types and movesets as Chest Form Gimmighoul.
  - Ogerpon
    - All Ogerpon forms are forced to have the same movesets and stats.
  - Terapagos
    - All Terapagos forms are forced to have the same types and movesets.

</details>

- Added a hidden [debug menu](https://github.com/CyanSMP64/NatDexExtension/wiki/Debug-menu)
  - Intended to be used for non-IronMON challenges such as Nuzlocke or Soul Link for doing things such as generating Rare Candies or EV training.
  - Using the debug menu in an IronMON run, outside of troubleshooting, is strictly disallowed.
- Modern HM mode
  - This is togglable in the options menu, in case you prefer Classic mode.
  - Modern mode adds an HM menu to the start menu.
  - To use HM moves in the overworld in Modern mode, you only need the HM and the respective Gym Badge.
    - In Classic mode, you additionally need the field move on one of your Pokémon.
  - If you have an HM move taught by means other than HM (see below), you will need the HM item to use it in the overworld. This was implemented to prevent breaks in story progression, such as skipping S.S. Anne if you have a Pokémon with Cut.
- HM moves can now be forgotten at any time
- Deoxys can now change form.
  - By interacting with the meteorite in Prof. Cozmo's house in Fallarbor Town (Emerald), or the meteorite on display at Pewter City Museum (FireRed), Deoxys will react to the meteorite and change its form accordingly.
- Rotom can now change form.
  - By interacting with boxes in Oak's/Birch's Lab, a Rotom can change its form and learn a special move.
  - These boxes will not trigger the form changing event until the first rival battle is completed.
- Pokémon name suffixes (such as -M for Mega Evolutions) no longer display in game. The randomizer handles suffixes now so they still display in the logs.
  - In Emerald, the form name will still display in the starter selection screen.
- Removed Super Kaizo mode. Super Kaizo features are now built into the randomizer (see below).
- New battle item: X Sp. Def
  - X Sp. Defs are now sold in select shops
- NPC Trainers' Pokémon can now have either of their two abilities if applicable, à la HG/SS.
- NPC Trainers' Pokémon can now have any Poké Ball.
- NPC Trainers can also use Shiny Pokémon. 1/256 chance. If the rival's starter is Shiny, it will stay Shiny for the entire run.
  - This can be disabled in the randomizer
- All NPC Trainers can use Pokémon of either gender
- You can now quickly run from wild battles using the B button, unless the wild Pokémon is Shiny.
- HP and EXP bars move twice as fast
- Hidden items now continue to sparkle permanently until they are picked up.
- You will now receive one Premier Ball for every 10 Poké Balls of any type purchased in bulk.
- Nicknames can now be up to 12 characters long.
- The maximum EVs per stat is now 252 instead of 255.
- Vitamins no longer have a cap of 100 EVs per stat.
- "Pound" placeholder level-up learnsets changed partially to current generation moves
  - TM, HM, Move Tutor and Egg moves have also been set.
- Added moves: Air Slash, Shadow Sneak, Leaf Storm, Struggle Bug, Play Nice
  - These sound like random choices, but there's a reason. Air Slash and Leaf Storm are there for changing Rotom's form. The others are so that all Pokémon can at least start with *something* if the player chooses not to randomize movesets (e.g. Struggle Bug is the only move Blipbug learns by level-up)
  - These moves have the properties they had in the generation they were introduced. This means Struggle Bug is only 30 power instead of the 50 it would have otherwise.
- All future-gen moves and Abilities are defined in the game's code for ease of future implementation. Currently they are placeholders that do nothing.
- New evolution item: Regional Mineral
  - When held by a certain Pokémon, this item enables them to undergo an evolution into their regional form instead of their native form. The item is consumed upon evolution.
- New key items:
  - Gracidea
    - Can be obtained in the Berry Master's house (Emerald) or in the Four Island Pokémon Center (FireRed) if you have a Shaymin in your party.
    - Transforms a Shaymin into its Sky Forme if it is not frozen.
  - Prison Bottle
    - Can be obtained in any Poké Mart if you have a Hoopa in your party.
    - Transforms a Hoopa Confined into Hoopa Unbound or vice versa.
- The following evolution methods have been changed:
```
  - Pikachu   -> Raichu-A     | Thunder Stone (Female only) -> Thunder Stone (while holding Regional Mineral)
  - Exeggcute -> Exeggutor-A  | Leaf Stone (Female only)    -> Leaf Stone (while holding Regional Mineral)
  - Cubone    -> Marowak-A    | None                        -> Level 28 (while holding Regional Mineral)
  - Koffing   -> Weezing-G    | Level 35 (Female only)      -> Level 35 (while holding Regional Mineral)
  - Quilava   -> Typhlosion-H | Level 36 (Female only)      -> Level 36 (while holding Regional Mineral)
  - Mime Jr.  -> Mr. Mime-G   | Level 15 (Female only)      -> Level 15 (while holding Regional Mineral)
  - Dewott    -> Samurott-H   | Level 36 (Female only)      -> Level 36 (while holding Regional Mineral)
  - Petilil   -> Lilligant-H  | Sun Stone (1/2 chance)      -> Sun Stone (while holding Regional Mineral)
  - Rufflet   -> Braviary-H   | None                        -> Level 54 (while holding Regional Mineral)
  - Doublade  -> Aegislash    | Dusk Stone (Male only)      -> Dusk Stone
  - Doublade  -> Aegislash-B  | Dusk Stone (Female only)    -> None
  - Goomy     -> Sliggoo-H    | Level 40 (Female only)      -> Level 40 (while holding Regional Mineral)
  - Bergmite  -> Avalugg-H    | Level 37 (Female only)      -> Level 37 (while holding Regional Mineral)
  - Dartrix   -> Decidueye-H  | Level 34 (Female only)      -> Level 34 (while holding Regional Mineral)
  - Rockruff  -> Lycanroc     | Level 25 (Atk > Def)        -> Sun Stone
  - Rockruff  -> Lycanroc-M   | Level 25 (Atk < Def)        -> Moon Stone
  - Rockruff  -> Lycanroc-D   | Level 25 (Atk = Def)        -> Dusk Stone
  - Cosmoem   -> Solgaleo     | Level 53 (1/2 chance)       -> Level 53 (in any map except caves)
  - Cosmoem   -> Lunala       | Level 53 (1/2 chance)       -> Level 53 (in a cave)
  - Toxel     -> Toxtricity   | Level 30 (Male only)        -> Level 30
  - Toxel     -> Toxtricity-L | Level 30 (Female only)      -> Level 30 (Low Key nature*)
* Lonely, Bold, Relaxed, Timid, Serious, Modest, Mild, Quiet, Bashful, Calm, Gentle, Careful natures
```
  - Rufflet can no longer evolve into Hisuian Braviary with randomized evolutions
- Several Pokémon sprite updates and fixes
- Stats affected by nature are now coloured on the summary screen. Red = +10%; Blue = -10%
- Low-health beep only loops three times
- Smoke Ball animation removed
- Extended item names
- Decapitalize most in-game text
- Add the "É" and "é" characters to the naming screen
- The name input no longer automatically switches to lower case after entering the first character
- When starting a new game, the preset player gender option is chosen at random by RNG
- Version control
  - The game fails to load save files created on different versions
- Fix HP underflow due to evolution into a Pokémon with less base HP than the pre-evolution
  - In the case that the evolution has less HP, its current HP will not decrease.
- Fix hidden item sparkles not appearing while Surfing
- Fix Liquid Ooze activating the wrong Pokémon's Ability pop-up when interacted by Leech Seed
- Fix Intimidate pop-up activating against a Substitute

**FireRed changes**:
- Ability changes: Added outside-of-battle ability effects that were originally added in Emerald
  - **Sand Veil**: Halves wild encounter rate in sandstorm areas, despite FR/LG having none
  - **Static**: 50% chance to force Electric-type wild encounter
  - **Compound Eyes**: Increases chance of wild Pokémon holding items
  - **Intimidate & Keen Eye**: Halves wild encounter rate for Pokémon that would be 5 or more levels lower
  - **Synchronize**: 50% chance to force wild encounter of the same nature
  - **Magma Armor & Flame Body**: Halves number of egg cycles required to hatch eggs
  - **Magnet Pull**: 50% chance to force Steel-type wild encounter on land
  - **Pressure, Hustle & Vital Spirit**: 50% chance to force max level wild encounter
    - Note: This only applies to level ranges of individual encounter slots, such as Surfing and fishing encounters.
  - **Hyper Cutter**: Using Cut in the overworld removes a two-tile radius of tall grass
  - **Pickup**: Ported the Pickup formula from Emerald. The item roster changes dynamically by the Pokémon's level.
  - **Cute Charm**: 2/3 chance to force wild encounter of the opposite gender
  - **Swarm**: Cries heard in the overworld play twice as frequently
  - **Arena Trap**: Doubles wild encounter rate
  - **White Smoke**: Halves wild encounter rate
- Fix vanilla Unown crash. Unown can now spawn in the wild
- Move Maniac has moved to Cinnabar Lab. (sorry)
- Field TMs are now randomized. Not the moves themselves (those are already randomized), but the TM index numbers.
- Gift items from Professor Oak's aide (Everstone, Dowsing Machine, Amulet Coin, Exp. Share) are now given based on the number of Pokémon registered as caught in the National Pokédex, instead of the Kanto Pokédex.
- On the S.S. Anne, the rooms are colour-coded based on the NPCs that are inside.
  - Yellow indicates a room with Trainers
  - Blue indicates a room with a Trainer that sees you immediately as you enter. Avoid entering these rooms before the rival battle!
  - ![](https://i.postimg.cc/MZNkZP0d/pokefirered-rev1-0.png)
- By defeating Brock, you unlock the post-Brock DLC. Enjoy it while you can
  - Spoiler: This is merely a meme. I only renamed the Boulder Badge.
- Speaking of memes, the S.S. Anne ship has a 1% chance to depart backwards.
- The Pokédex has a much faster loading time than before.
- Fix Erika's TM19 dialogue
- Fix wrong warps on Two Island and Seven Island
- Fix a hidden item sparkle trigger at Canyon Entrance that freezes the game
- Fix crash when evolving Charjabug
- Remove the berry fix menu (B + Select on title screen)

**Emerald changes**:
- You are required to have at least two Pokémon in your party to access Mossdeep Gym.
- Berry planting is back
- Match Call is back
- The rival battle in Rustboro is optional again
- Port black-out money loss calculation from FR/LG
- You can now run in Pacifidlog Town and on the bridges in Fortree City.
- You no longer need to talk to Dock at the Slateport Shipyard, as the Aqua Grunts don't obstruct the museum entrance anymore.
- Restricted legendaries, mythicals and item/Ability-activated forms of Pokémon are now banned from participating in battle facilities.
- Removed Kaizo Police NPC

**Randomizer changes**:
- Added launchers
- HM moves can now appear as level-up moves, as TM moves, as Tutor moves and as egg moves
- Certain forms of Pokémon now have weighted probabilities of appearing, for example all four forms of Gourgeist combined has the same probability as most other Pokémon. This also applies to gendered forms such as Meowstic.
- Added a new option: Pokémon Evolutions -> Same Typing -> Match Post-Evolution Typing
  - Uses the post-evolution typing to determine the typing of the random evolution. For example, it lets a Pikachu holding a Regional Mineral evolve into either an Electric- or Psychic-type, instead of only an Electric-type.
  - This option is enabled by default in all IronMON settings files. You can disable it if you prefer using the pre-evolution typing.
- Random Evolution Every Level
  - The evo-every-level logic is removed from the randomizer and instead handled by the game with a flag, so now the evolution is purely random with no loops. Like before, these random evolutions will only target Pokémon in the same Exp. curve.
  - The evolution is purely random and handled by the in-game RNG, rather than the randomizer. So, there will be no evolution data in the randomizer logs
- Added Smart AI Mode
  - Self-explanatory. Gives Smart AI to all Trainers
- Hidden Item Sparkles
  - This is now toggleable in the randomizer
- Modern Exp Scale (experimental)
  - Experience system introduced in Black & White where you gain more Exp. for defeating Pokémon that are a higher level than yours.
  - The experience multiplier from defeating a Trainer's Pokémon is 1x (as of Gen VII+), instead of 1.5x.
    - This will result in the amount of Exp. gained throughout a run being significantly lower, so consider this a "hard mode" of sorts.
  - This is disabled in the settings files.
- Force Highest Level Encounters
  - Ported from something-smart's IronMON Randomizer. Disabled by default
- Fix randomized types for Pokémon and moves unable to roll the Fairy type
- The character limit for custom Trainer names was increased from 10 to 15
- The character limit for custom Trainer classes was increased from 12 to 15
- Custom Trainer names and classes can now contain Japanese characters.
  - The control string `\c~` must precede any Japanese characters. If you want to switch back to English in the middle of a name, use `\c^`. Only hiragana, katakana, rōmaji, and the punctuation characters `！？。ー・⋯` are supported; kanji is not supported. Both the `\c~` and `\c^` control strings use up 2 character slots, so keep the character limit in mind.
  - Usage example: `\c~はつねミク`, `\c~シ smile ツ`
- The "Legendary" and "Strong Legendary" lists are no longer set based on BST, instead, using [Serebii's Legendary Pokémon list](https://www.serebii.net/pokemon/legendary.shtml) to categorize Legendary and Mythical Pokémon as "Strong Legendaries", with Sub-Legendary Pokémon being categorized as "Legendaries".
  - **Warning: As a result of this, many unbanned species, including low BST species such as Cosmog/Cosmoem, are considered strong Legendaries/Mythicals. They will be on the Slow Exp. curve and will evolve into other strong Legendaries if they do evolve**
    - this also means vigoroth can evolve into regigigas in kaizo now
- Limiting the BST of wild Pokémon has become more user friendly.
  - Instead of "Randomize in-game trade OTs" doubling as a BST limit toggle (off = 640; on = 599), this is now set in the Wild Pokémon tab. 
    - You can also choose if you want to ban Pokémon categorized as "Only strong Legendaries and Mythicals", "All Legendaries and Mythicals", and "All Legendaries, Mythicals, UBs and Paradox".
  - ![](https://i.postimg.cc/26McwfJK/image.png)
- Randomizer now fails to load non-Gen 3 ROMs.
- Randomizer now fails to load settings for the vanilla randomizer or earlier versions of the Nat. Dex randomizer.
  - The settings string structure has changed in this version, so older settings strings/files would be incompatible anyway.
- Removed redundant options

**Tracker extension changes**:
- Tracked Abilities, moves and stat markings get automatically copied to other forms if applicable.
- Added "[Chaos Kaizo](https://gist.github.com/UTDZac/c8c3a84553840f8eabb063be80a33ee7)", "[Evo Kaizo](https://pastebin.com/puyAqPyt)", "[Survival Revival](https://github.com/Reimittv/SurvivalRevivalIronMON)" and "[IronMON Journey](https://gist.github.com/PappyQC/b9e28068ba4abbbdf191dd33625b737d)" settings files

**IronMON ruleset changes**:
- Standard and Ultimate IronMON
  - The only banned Pokémon are those categorized as Strong Legendary or Mythical by [Serebii's Legendary Pokémon list](https://www.serebii.net/pokemon/legendary.shtml), unless obtained via an evolution. Sub-Legendaries are fine. Any Legendary/Mythical Pokémon 600 BST or below, **except Cosmoem** if playing Ultimate, may be chosen as the starter and used in a run.
- Kaizo and harder
  - The only banned Pokémon are any Pokémon 600 BST or higher (unless obtained via an evolution), as well as those categorized as Strong Legendary or Mythical by [Serebii's Legendary Pokémon list](https://www.serebii.net/pokemon/legendary.shtml). Sub-Legendaries are fine. Any Legendary/Mythical Pokémon 600 BST or below, **except Cosmoem**, may be chosen as the starter and used in a run.
  - Changing Deoxys and Shaymin forms is allowed. However, the Move Reminder may only be used if they are in the form they started as.
- All rulesets
  - Changing Hoopa's form into Hoopa Unbound is not allowed.
- Changing Rotom's form *is* allowed, as the different appliance forms only provide a type change and a special move. Movepools, Abilities and stat spreads remain the same.
- Ultimate and harder
  - HM moves are allowed to be used in battle, as long as the moves are not taught with the HM items.
- Survival IronMON
  - If you have Cut on your moveset but don't have the HM01 yet, you cannot hold banned items until you have the HM01.
- ([Evo Kaizo](https://pastebin.com/puyAqPyt))
  - There are no evo loops.
  - There is no HP underflow.
  - Any Pokémon can be chosen as a starter unless it is categorized as a Strong Legendary or Mythical by [Serebii's Legendary Pokémon list](https://www.serebii.net/pokemon/legendary.shtml). Sub-Legendaries are fine.
  - Pivots are banned, no exceptions.
  - The Move Reminder is banned.
- **Play the game however you like. Feel free to bend the rules in ways that make it more fun for you.**
  - Please note, however, that this may result in [Hall of Fame](https://docs.google.com/spreadsheets/d/1n57wetyqy9Pm4z8ZVo2kyWMCho30qRhZMxuNfK0K0XI/edit?usp=sharing) ineligibility depending on playstyle.
- Q: Why only ban Cosmoem? Why not also ban Cosmog, Phione, Meltan, Calyrex?
  - A: Due to the new Legendary categorization, Cosmoem can now only evolve into high-BST restricted Legendaries when Exp Curves are standardized for "Strong Legendaries". Cosmog, on the other hand, can only evolve into base Calyrex (500 BST).

# v1.1.3
April 30, 2024

General changes:

- Going forward, Smart AI patches for Super Kaizo will not be compatible with Nat. Dex. This is because of the following new feature:
- **Super Kaizo mode**
  - At the start of the game you will be prompted by Mom to optionally enable it
  - All trainers have Smart AI
  - Hidden item events and sparkles are deactivated, excluding the ones in dungeons (except renewable hidden items), and the ones prior to Roxanne (Emerald) and Mt. Moon (FireRed)
  - Seashore House (Emerald) and every room on the S.S. Anne with Trainers (FireRed) are blocked off.
  - (FireRed) Route 25 and Route 24 post Nugget Bridge are blocked off until the player has received the Cascade Badge
  - (FireRed) Celadon Game Corner is blocked off until the player has received the Rainbow Badge

Tracker extension changes:

- Fix Emerald not tracking the enemy's Truant

# v1.1.2
April 25, 2024

General changes:
- The following evolution methods have been changed:
```
 - Cherubi -> Cherrim   | Level 25 (Male only)   -> Level 25
 - Cherubi -> Cherrim-S | Level 25 (Female only) -> None
```

Tracker extension changes:
- Fix Snorunt and Dusclops evolution methods
- Show version number on the winning screen
  - It is recommended to send a screenshot showing this screen when posting for Hall of Fame

# v1.1.1
April 21, 2024

General changes:
- The following evolution methods have been changed:
```
 - Sliggoo-H -> Goodra-H | Level 40 -> Level 50
```
- Faster fishing
- Add all gender difference sprites
- Add shiny sprites for Castform
- Add ability pop-up for Hyper Cutter, Clear Body and White Smoke preventing Intimidate
- Add ability pop-up for Limber preventing paralysis by Zap Cannon
- Add ability pop-ups for Limber, Water Veil and Immunity preventing status by Synchronize
- Fix [Synchronize Pop-Up Glitch](https://clips.twitch.tv/ProductiveResilientOrangeDxCat-nomSxXg9tbuByuJe)

FireRed changes:
- You will now receive a Premier Ball each time you purchase 10 or more Poké Balls at once
- Add a deliberate crash at the start of the game to punish users using original Tracker settings

Emerald changes:
- Remove warp to Mossdeep City upon healing by talking to Mom

Tracker extension changes:
- Update random evolution data, thanks Moddl for the data
- [mGBA] Add missing type resources [#1](https://github.com/CyanSMP64/NatDexExtension/pull/1)
- Fix incorrect supporting version check [#2](https://github.com/CyanSMP64/NatDexExtension/pull/2)

Randomizer changes:
- Add regional forms to Limit Pokémon tab

# v1.1.0
March 28, 2024

General changes: 
- Nat. Dex Tracker has been retired, and replaced with an extension for the core tracker.
  - Bundled with the tracker extension is everything you will need, from ROM patches to Randomizer settings files.
- Pokémon from the Indigo Disk DLC, as well as previously missing forms.
  - Archaludon, Hydrapple, Gouging Fire, Raging Bolt, Iron Boulder, Iron Crown, Terapagos, Pecharunt
  - Pikachu-Cap/Cosplay, Pichu-Spiky, Pikachu-Partner, Eevee-Partner
  - Cherrim-Sunshine*, Aegislash-Blade, Eiscue-Noice, Morpeko-Hangry, Terapagos-Terastal, Terapagos-Stellar
    - *Cherrim-Sunshine has PL:A stats
  - Basculin-Blue, Meowstic-Female, Toxtricity-Low-Key, Basculegion-Female, Oinkologne-Female, Gimmighoul-Roaming
  - Pumpkaboo-Small, -Large, -Super, Gourgeist-Small, -Large, -Super
  - Lycanroc-Midnight, -Dusk
  - Eternamax Eternatus
    - This Pokémon is purely a joke, and is restricted by the Randomizer RNQS files. You can optionally allow this Pokémon to appear if you're a daredevil.
- Update learnsets of Indigo Disk returning Pokémon
- Draining Kiss now heals back 75% of the damage dealt.
- Increased bag space even more, from 60 to 120
- Every Pokémon can now learn moves upon evolving again, but with a randomizer setting.
  - If you decide to do an Evo-Every-Level challenge, consider turning this off
- Hidden items will sparkle when you get close
- Updated experience yields to the current generation while maintaining experience balance.
  - This mostly impacts Wishiwashi Schooling form.
- Metal Coat, King's Rock, Upgrade, Deep Sea Tooth, Deep Sea Scale and Dragon Scale now double as evolution stones, just like in Pokémon Legends: Arceus.
- New evolution items: Linking Cord, Razor Claw, Razor Fang, Dubious Disc
- The following evolution methods have been changed:
```
 - Pikachu      -> Raichu        | Thunder Stone -> Thunder Stone (Male only)
 - Pikachu      -> Raichu-A      | None          -> Thunder Stone (Female only)
 - Poliwhirl    -> Politoed      | Level 37      -> King's Rock
 - Kadabra      -> Alakazam      | Level 37      -> Linking Cord
 - Machoke      -> Machamp       | Level 37      -> Linking Cord
 - Graveler     -> Golem         | Level 37      -> Linking Cord
 - Slowpoke     -> Slowking      | Water Stone   -> King's Rock
 - Haunter      -> Gengar        | Level 37      -> Linking Cord
 - Onix         -> Steelix       | Level 30      -> Metal Coat
 - Exeggcute    -> Exeggutor     | Leaf Stone    -> Leaf Stone (Male only)
 - Exeggcute    -> Exeggutor-A   | None          -> Leaf Stone (Female only)
 - Koffing      -> Weezing       | Level 35      -> Level 35 (Male only)
 - Koffing      -> Weezing-G     | None          -> Level 35 (Female only)
 - Rhydon       -> Rhyperior     | Level 52      -> King's Rock
 - Seadra       -> Kingdra       | Level 40      -> Dragon Scale
 - Scyther      -> Scizor        | Level 30      -> Metal Coat
 - Scyther      -> Kleavor       | Moon Stone    -> King's Rock
 - Electabuzz   -> Electivire    | Level 40      -> Thunder Stone
 - Magmar       -> Magmortar     | Level 40      -> Fire Stone
 - Porygon      -> Porygon2      | Level 30      -> Upgrade
 - Quilava      -> Typhlosion    | Level 36      -> Level 36 (Male only)
 - Quilava      -> Typhlosion-H  | None          -> Level 36 (Female only)
 - Gligar       -> Gliscor       | Level 36      -> Razor Fang
 - Sneasel      -> Weavile       | Level 40      -> Razor Claw
 - Porygon2     -> Porygon-Z     | Level 42      -> Dubious Disc
 - Feebas       -> Milotic       | Level 35      -> Water Stone
 - Dusclops     -> Dusknoir      | Level 47      -> Dusk Stone
 - Clamperl     -> Huntail       | Level 30      -> Deep Sea Tooth
 - Clamperl     -> Gorebyss      | Water Stone   -> Deep Sea Scale
 - Cherubi      -> Cherrim       | Level 25      -> Level 25 (Male only)
 - Cherubi      -> Cherrim-S     | None          -> Level 25 (Female only)
 - Mime Jr.     -> Mr. Mime      | Level 15      -> Level 15 (Male only)
 - Mime Jr.     -> Mr. Mime-G    | None          -> Level 15 (Female only)
 - Happiny      -> Chansey       | Level 15      -> Shiny Stone
 - Dewott       -> Samurott      | Level 36      -> Level 36 (Male only)
 - Dewott       -> Samurott-H    | None          -> Level 36 (Female only)
 - Boldore      -> Gigalith      | Level 37      -> Linking Cord
 - Gurdurr      -> Conkeldurr    | Level 37      -> Linking Cord
 - Petilil      -> Lilligant     | Sun Stone     -> Sun Stone (1/2 chance)
 - Petilil      -> Lilligant-H   | None          -> Sun Stone (1/2 chance)
 - Karrablast   -> Escavalier    | Level 35      -> Linking Cord
 - Shelmet      -> Accelgor      | Level 35      -> Linking Cord
 - Espurr       -> Meowstic      | Level 25      -> Level 25 (Male only)
 - Espurr       -> Meowstic-F    | None          -> Level 25 (Female only)
 - Doublade     -> Aegislash     | Dusk Stone    -> Dusk Stone (Male only)
 - Doublade     -> Aegislash-B   | None          -> Dusk Stone (Female only)
 - Spritzee     -> Aromatisse    | Level 32      -> Linking Cord
 - Swirlix      -> Slurpuff      | Level 32      -> Linking Cord
 - Goomy        -> Sliggoo       | Level 40      -> Level 40 (Male only)
 - Goomy        -> Sliggoo-H     | None          -> Level 40 (Female only)
 - Phantump     -> Trevenant     | Level 30      -> Linking Cord
 - Pumpkaboo    -> Gourgeist     | Level 30      -> Linking Cord
 - Bergmite     -> Avalugg       | Level 37      -> Level 37 (Male only)
 - Bergmite     -> Avalugg-H     | None          -> Level 37 (Female only)
 - Dartrix      -> Decidueye     | Level 34      -> Level 34 (Male only)
 - Dartrix      -> Decidueye-H   | None          -> Level 34 (Female only)
 - Rockruff     -> Lycanroc      | Level 25      -> Level 25 (ATK > DEF)
 - Rockruff     -> Lycanroc-M    | None          -> Level 25 (ATK < DEF)
 - Rockruff     -> Lycanroc-D    | None          -> Level 25 (ATK = DEF)
 - Cosmoem      -> Solgaleo      | Level 53      -> Level 53 (1/2 chance)
 - Cosmoem      -> Lunala        | None          -> Level 53 (1/2 chance)
 - Applin       -> Appletun      | Level 35      -> Sun Stone
 - Toxel        -> Toxtricity    | Level 30      -> Level 30 (Male only)
 - Toxel        -> Toxtricity-L  | None          -> Level 30 (Female only)
 - Sinistea     -> Polteageist   | Level 33      -> Moon Stone
 - Milcery      -> Alcremie      | Level 30      -> Shiny Stone
 - Duraludon    -> Archaludon    | None          -> Metal Coat
 - Kubfu        -> Urshifu       | Moon Stone    -> Dusk Stone
 - Lechonk      -> Oinkologne    | Level 18      -> Level 18 (Male only)
 - Lechonk      -> Oinkologne-F  | None          -> Level 18 (Female only)
 - Charcadet    -> Armarouge     | Fire Stone    -> Sun Stone
 - Charcadet    -> Ceruledge     | Level 30      -> Moon Stone
 - Dipplin      -> Hydrapple     | None          -> Friendship
 - Poltchageist -> Sinistcha     | Level 33      -> Moon Stone
 - Graveler-A   -> Golem-A       | Level 37      -> Linking Cord
 - Slowpoke-G   -> Slowbro-G     | Level 37      -> Water Stone
 - Slowpoke-G   -> Slowking-G    | Water Stone   -> King's Rock
 - Sneasel-H    -> Sneasler      | Level 40      -> Razor Claw
 - Basculin-W   -> Basculegion   | Level 35      -> Level 35 (Male only)
 - Basculin-W   -> Basculegion-F | None          -> Level 35 (Female only)
 - Pumpkaboo-S  -> Gourgeist-S   | None          -> Linking Cord
 - Pumpkaboo-L  -> Gourgeist-L   | None          -> Linking Cord
 - Pumpkaboo-X  -> Gourgeist-X   | None          -> Linking Cord
 - Gimmighoul-R -> Gholdengo     | None          -> Level 50
```
- Added Gen 5+ ability pop-ups
- Added cries for Mega Evolutions
- You can now sell Moon Stones
- Bugfix: If a Pokémon has been hit by Foresight or Odor Sleuth, all of Fairy's offensive and defensive type effectiveness checks are ignored
- Bugfix: Hisuian Sneasel should be Fighting/Poison, not Poison/Fighting
- Tracker bug: Fix incorrect evolution method abbreviations leftover from beta
- Randomizer: Reduce upper limit of level scaling to 60%.
  - This is due to the settings string storing this value as signed 7-bit, between -64 and +63.
- Randomizer: Fix the "Limit Pokemon" option not being saved in settings strings.
- Randomizer: Reworked the Limit Pokemon tab by taking alternate forms into account.
  - For example, Alolan forms will only appear if both Gen 1 and Gen 7 are selected
- Randomizer: You can now disable Megas by going to the "Limit Pokemon" tab
- Randomizer: The Standard and Ultimate settings now ban wild encounters with 641+ BST Pokémon.
  - This was done in a hacky way by using a different ban list when in-game trade OTs are not randomized
- Scrapped custom dex entries, replacing them with generic entries.

FireRed changes:
- Compatible with the [Smart AI v1](https://github.com/tom-overton/pokefirered/tree/smart-ai) (**not v2**) patch for Super Kaizo
- The Move Reminder has moved to Celadon City. His house is west of the Pokémon Center.
- An NPC outside of Rock Tunnel will give you HM05 Flash.

Emerald changes:
- Compatible with the [Smart AI](https://github.com/CyanSMP64/Emerald_Smart_AI/releases/tag/smart-ai) patch for Super Kaizo
- Moved the Nurse in Petalburg Woods to the bottom-right of the map.

# v1.0.2
December 10, 2023

- Update IronMON Tracker to v6.4.1
- Re-re-balance Exp.
  - Not too big of a difference this time, but the Exp. curve should now be mathematically accurate to vanilla Gen 3. No more Exp. rebalancing
- Fix an oversight: Ultra Beasts can now appear in the wild
- Several Pokémon, including most Stone evolution Pokémon, have more level 1 moves which can be taught for Heart Scales in Fallarbor Town
  - Only select Pokémon now learn moves upon evolution, based on their current generation learnset. They can still be taught for Heart Scales.
- Randomizer: Add gens 1-9 to Limit Pokémon tab
  - Whichever gen is selected will add the Pokémon that were introduced in that gen. For example Gen 6 includes all Megas
- Add in-game option to toggle BGM, replacing the Mono/Stereo sound option
- Fast text speed is now instant
- Modernized move and ability names - increased character limit to prep for the future
- Fix Hidden Power oversight which would result in certain trainers having instead of Hidden Power Dark, Hidden Power Fairy, which shouldn't exist
- Update sprites: Gyarados front/back, Duraludon front/back, Wyrdeer front/back, Basculegion male front/back, Basculegion female front/back, Overqwil front/back, Enamorus front, Enamorus-Therian back, Sprigatito front/back, Meowscarada front/back, Crocalor front/back, Quaxly front/back, Quaxwell front/back, Quaquaval front/back, Armarouge front/back, Ceruledge front/back, Shroodle front, Rellor front/back, Rabsca front/back, Flittle front/back, Espathra front/back, Bombirdier front/back, Cyclizar front/back, Farigiraf front/back, Dipplin front/back, Munkidori front/back, Mega Pidgeot front/back, Mega Glalie front, Substitute front/back
- Fix some broken sprites
- Four digit support for dex numbers
- Add a few Pokédex entries. Don't hesitate to submit your own: https://tinyurl.com/NatDexEntry

# v1.0.1
November 14, 2023

- Rebalance Exp.
  - This should prevent the player from overleveling in the late game, to be closer to vanilla
- Restore PokéMart items for Survival players
- Add Random Evolution data to the Tracker. (thanks Moddl for the data)
- Fix Hisuian Electrode learnset overflow (thanks Weird0 for pointing this out)
- Fix a few Tracker related issues
- Fix a few broken sprites
- Fix a bug that displays the incorrect Pokémon sprite in the evolution scene if it has a gender or form difference
- Add a few Pokédex entries. Don't hesitate to submit your own: https://forms.gle/ELaS2bohRAaqgFpt6

# v1.0.0
November 7, 2023

- Update IronMON Tracker to v8.3.9
  - This fixes the Congratulations message randomly popping up
- Update some PLA species info to SV, including Exp. yields
- Stantler can now evolve at level 41
- Kaizo/Survival: Pokémon such as Vigoroth and Cosmoem can no longer evolve into 601+ BST Legendaries. Non-Legendaries and Megas are still available
- You no longer get automatically warped to the lab after the first rival battle if you win while poisoned.
- Oversight: Dewott can no longer evolve into Hisuian Samurott
- Bug: Fix Transform's interaction with gender differences
  - In addition, fix the Pokédex registration page displaying the incorrect gender sprite then changing palette without changing sprite
- Fix Kyurem W and Kyurem B having swapped names on the Tracker
- Fix Farigiraf and Scovillain menu icon sprites
- Revert cringe rival dialogue.
- Update sprites: Dipplin front, Reshiram front, Spritzee front, Zigzagoon front, Hisuian Decidueye front/back, Hisuian Zoroark front/back, Ursaluna front/back, Bloodmoon Ursaluna front/back, Fuecoco front/back, Skeledirge back, Pawmi back, Pawmo back, Pawmot back, Fidough front/back, Dachsbun front/back, Bellibolt front/back, Brambleghast back, Scovillain front/back, Cetoddle front/back, Cetitan front/back, Dudunsparce front, Dudunsparce three-segment front, Roaring Moon front/back/shiny
- Add gender difference sprites for Combee
- Add the rest of the Alcremie forms. There are 63 different forms randomly selected based on PID
- Add menu icons for the rest of Ogerpon's mask forms.
- Add animation for Fairy Wind
- Add cry of Bloodmoon Ursaluna
- Prepare potential port to FRLG

# v0.7.1-beta
October 24, 2023

- HOTFIX: Randomizing move tutor compatibility will cause the game to lock up on a black screen when entering the party menu. The Ultimate settings file uses this setting.
- Added evolution stones: Shiny Stone, Dusk Stone, Dawn Stone, Ice Stone
- Eevee is now able to evolve by Leaf Stone, Ice Stone and Dawn Stone.
- The following evolution methods have been changed:
```
 - Magneton    -> Magnezone    | Level 40    -> Thunder Stone
 - Togetic     -> Togekiss     | Sun Stone   -> Shiny Stone
 - Murkrow     -> Honchkrow    | Moon Stone  -> Dusk Stone
 - Misdreavus  -> Mismagius    | Moon Stone  -> Dusk Stone
 - Nosepass    -> Probopass    | Level 34    -> Thunder Stone
 - Snorunt     -> Froslass     | Moon Stone  -> Dawn Stone (Female only)
 - Roselia     -> Roserade     | Leaf Stone  -> Shiny Stone
 - Kirlia      -> Gallade      | Sun Stone   -> Dawn Stone (Male only)
 - Minccino    -> Cinccino     | Sun Stone   -> Shiny Stone
 - Lampent     -> Chandelure   | Fire Stone  -> Dusk Stone
 - Floette     -> Florges      | Leaf Stone  -> Shiny Stone
 - Doublade    -> Aegislash    | Moon Stone  -> Dusk Stone
 - Charjabug   -> Vikavolt     | Level 36    -> Thunder Stone
 - Crabrawler  -> Crabominable | Level 25    -> Ice Stone
 - Applin      -> Dipplin      | Sun Stone   -> Dawn Stone
 - Cetoddle    -> Cetitan      | Water Stone -> Ice Stone
 - Sandshrew-A -> Sandslash-A  | Water Stone -> Ice Stone
 - Vulpix-A    -> Ninetales-A  | Water Stone -> Ice Stone
 - Darumaka-G  -> Darmanitan-G | Water Stone -> Ice Stone
```
- Mime Jr. can no longer evolve into Galarian Mr. Mime
- Bergmite can no longer evolve into Hisuian Avalugg
- Increased bag Items pocket size from 30 to 60
- Added menu sprite for Paldean Wooper
- Improved sprites: Tyrantrum back, Goodra front, Mega Garchomp front and back, Mega Latias front, Mega Latios front, Hisuian Goodra front, Galarian Moltres front and back

# v0.7.0-beta
October 22, 2023

- Added Pokémon from the Teal Mask DLC
- Removed the following alt. forms from the randomizer pool: Basculin-B, Aegislash-B, Lycanroc-M, Lycanroc-D, Eiscue-N. You can still encounter them but they are their base form whose form appearance is randomly determined by its PID. (TODO: Fix cries)
- Added gender based evolutions in the cases of Burmy, Salandit and Combee
- Added Burmy Sandy Cloak and Burmy Trash Cloak
- Update base stats of Cresselia, Zacian, Zamazenta to the current generation. Cresselia is now legal in Kaizo
- Update level up learnset levels to the current generation.
- Making a Pokémon evolve rewards you with one free move
- Fixed the logs showing two or more instances of the same evolution method on the same Pokémon: for example Pikachu having two Thunder Stone evolutions. It has one now and it cannot evolve into either Kantonian nor Alolan Raichu.
- Renamed Basculin-W to Basculin-H "Hisuian Basculin"
- Added encounter music for Sinnoh and Unova legendaries
- Added a secret end screen
- Update Gen IX menu icon appearances
- Added preset player names based on names of IronMON streamers

# v0.6.3-beta
October 11, 2023

- Fixed a non-gamebreaking albeit funny bug where Mr. Briney will run across the water to Dewford from Petalburg without the boat
- Removed all overworld nurses in the early game except for the one in Petalburg Woods.
- Reverted all spinning trainers in the early game
- Berry trees are back in the game for Ultimate players
- Upgrade Sigilyph's back sprite
- Added randomizer settings for Ultimate and Survival

# v0.6.2-beta
October 8, 2023

- Initial public beta release