## v1.0.0 to present
- When Thunderbolt is used, the sound of the move may get stuck playing infinitely until the game is rebooted via either a soft or hard reset. [Clip](https://clips.twitch.tv/ChillyPeacefulDinosaurMVGame-v7zfogfi_ihKu8Rp)
  - Other moves such as Fire Blast are also known to have this effect, although not quite as jarringly.
  - [This glitch also exists in every vanilla Gen 3 game.](https://bulbapedia.bulbagarden.net/wiki/List_of_battle_glitches_in_Generation_III#Stuck_audio_bug) I have put this up here only due to being reported multiple times. At the time of writing, there is no known fix to this.

## v1.2.0 to v1.2.1
- _(Fixed internally)_ In FireRed, you get softlocked in the cutscene where Oak upgrades your Pokédex after showing 60 or more Pokémon registered as caught.
  - As a temporary solution, you can escape the softlock by saving and loading the game in [debug mode](https://github.com/CyanSMP64/NatDexExtension/wiki/Debug-menu), then warping back to Pallet Town using `Utilities` -> `Warp to map warp` -> Group `03` -> Map `00` -> Warp `02` after the cutscene ends.
- _(Fixed internally)_ Shadow Sneak erroneously displays as a non-contact move on the Tracker
- _(Fixed internally)_ The randomizer does not correctly copy Zygarde's moveset to Mega Zygarde due to an oversight
- _(Fixed internally)_ When Present is used against a 1/2x resisted target (a Rock- or Steel-type), the effectiveness message "It's mostly ineffective…" will erroneously appear. Likewise if move types are randomized and Present is used against a 2x weak target, the effectiveness message "It's extremely effective!" will appear. These do not affect damage calculation, it is purely a visual error.

## v1.2.0
- Having the Static Ability in the lead slot can cause glitch Pokémon to appear in the wild while Surfing.
- If Fly is used from the HM menu in Modern HM mode after the party menu has been opened at least once and no one in the party knows Fly, the Trainer name or ID may corrupt and your Pokémon will stop obeying and gain boosted Exp as if it were a traded Pokémon.

## v1.1.3
- After defeating Erika, she gives TM19 and erroneously says it contains "GIGA DRAIN", as per the vanilla text. Check your bag for what TM19 actually contains.
- If Super Kaizo mode is enabled, the hidden items in Petalburg Woods pre-Roxanne will sparkle but cannot be picked up; only the hidden items post-Roxanne can be picked up.

## v1.1.0 to v1.1.3
- Hidden item sparkles will not activate while Surfing.
- In FireRed, a hidden item sparkle trigger at Canyon Entrance freezes the game.
- When Leech Seed interacts with Liquid Ooze, the wrong Pokémon's Ability will be revealed via pop-up.
- In FireRed, using a Stone to evolve a Charjabug will crash the game after the "THUNDERSTONE was used on Charjabug" screen appears.
  - As a temporary solution, you can avoid a crash by mashing A fast enough that the "THUNDERSTONE was used on Charjabug" screen gets skipped and Charjabug's sprite does not appear. It is highly recommended to create a save state before using the Stone, and to set up a key or button to autofire the A button.
- Intimidate will be revealed via pop-up despite nothing happening due to the target being behind a Substitute.
- On Two Island and Seven Island, many of the warps that lead to the main maps lead to the wrong warp location, such as the Pokémon Center exit leading to the harbor entrance

## v1.1.0 to v1.1.2
- The tracker does not track the enemy's Truant in Emerald
- In the end credits of FireRed, Pikachu's enlarged sprites use the incorrect colour palette.

## v1.1.0
- If an opponent's Pokémon with Synchronize inflicts burn, poison or paralysis on your Pokémon, their Ability will be revealed via pop-up.
[Clip](https://clips.twitch.tv/ProductiveResilientOrangeDxCat-nomSxXg9tbuByuJe)
- The random evolution data in the tracker extension is incorrect.
- In Emerald, healing by talking to Mom warps the player to Mossdeep City.