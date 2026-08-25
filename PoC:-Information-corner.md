# kiemkhach Docs
* [USER_GUIDE.md](https://github.com/kiemkhach/YugiohEditor/blob/master/USER_GUIDE.md) — illustrated end-user guide for creating/loading projects, editing resources and cards, building, and running the modified game.
* [ARCHITECTURE.md](https://github.com/kiemkhach/YugiohEditor/blob/master/ARCHITECTURE.md) — application structure, responsibilities, and data flows.
* [FILE_FORMATS.md](https://github.com/kiemkhach/YugiohEditor/blob/master/FILE_FORMATS.md) — container, LZSS, deck, card, text, and workspace formats.
* [DEVELOPMENT.md](https://github.com/kiemkhach/YugiohEditor/blob/master/DEVELOPMENT.md) — development workflow, conventions, testing, and extension guides.
* [JOEY_EXECUTABLE_ARCHITECTURE.md](https://github.com/kiemkhach/YugiohEditor/blob/master/JOEY_EXECUTABLE_ARCHITECTURE.md) — executable baseline, extended card-capacity runtime, patch points, and card-effect architecture.

# Documentation of Folder Structure in data.dat/J ###

* bust_up - Animation Engine Graphics (Joey)
* card - 1:1 Big Resolution Card Pictures (For Description Picture)
* deck_c - Deck Managment Files, Replay Windows, & Other! (reused?)
* duel - The Duel Engine
* janken - scissors stone paper minigame
* lan_duel - Lan Mode Graphics
* list - Collected Cards List
* mini - Minature Cards used in Battle/Deck Constructor/Deck View
* title - Title Screen Graphics & Positions

Notes

* data.dat/Voice/joey/[language]
one is enough and will be used as a fallback when other one is not there but selected over region.dat

# BIN/TXT files
> [!WARNING]
> The specifications described here apply to files that are ALREADY decompressed! By default, the BIN/TXT are compressed, so when you use extracted files from other mods, be aware that they are not always decompressed, because the tools weren't there yet at the time.

## list_card.txt
Not in the bin folder (`data\card\list_card.txt`) but contains data from the `.BIN` files and assigns information to those.
The commented out data is unused. It was probably used at development just to look up stuff (like the IDs) faster.
The file assigns a card image to the "Internal ID" from `card_intid.bin`. Starts at ID `0000` and ends at ID `1114` in JTP.

Example entry (Card Name, Internal Card ID, Card ID, Card graphic filename):
```
//	Slime Token
//	1114:[1923]
token_sl.bmp
```

## card_indx###.bin
Contains pointer table to the card_desc###.bin strings. Every pointer is 4 bytes long.

## card_desc###.bin
Contains card description strings in (cp-1252) encoding. Japanese variant is encoded in SJIS.
Strings are null terminated. - `0x00`
Line break seems to be double null terminator - `0x0000`
Pointers for every string are in the matching `card_indx###.bin` file, so it's all a bit redundant.

## card_id.bin
Contains the "real" card ID as a decimal number. 2 bytes long and unsigned. The ID is probably how the card was internal tracked in databases between all games?
`Mystical Elf` as example has the ID `0001`, but the real ID is `0842`. The ID also appears in list_card.txt.
```
//	Mystical Elf
//	0842:[0001]
SDY001.bmp
```
The first entry value of the file is `65535 - 0xFFFF`, because it's a dummy entry used for the backside graphic of the card. 

## card_intid.bin
The "internal" card ID. One could say it's a "security by obscurity" anti-feature.
`TODO: JTP structure is weird`

## card_name###.bin
Contains the card name strings (duh).
Every entry has a fixed size of `0x40 - 64` bytes.

## card_pack.bin
The file defines which cards are enabled in which of the three games. In principle, all three games have the same card database which contains 1114 cards.

Nine of those are not meant to be played: 
* 1 Blank spell
* 3 Egyptian God Cards, presumably because there weren't even playable in the OCG/TCG at the time
* 4 token cards used by token generating effects
* 1 lore card being Glory of the King's Hand from Duelist Kingdom.

Adding to that, three cards are unfinished in all three games 
* Obnoxious Celtic Guard
* Swift Gaia the Fierce Knight
* Masked Beast Des Gardius.

It seems they started with the full card list and then gradually enabled and programmed their effects as the games were released. By the time Joey released, the final enabled card pool was 771. Most of the remaining cards were OCG exclusive at the time of release however there were some other like Alligator's Sword Dragon that were also OCG exclusive yet they were part of the enabled card pool. On the other hand, Black Luster Soldier and his ritual were already released in the TGC and yet it is not part of the overall trilogy card pool so there's not apparent rule behind the chosen 771.

The interesting part is, all the disabled cards, including the 3 unfinished monsters are fully functional in the Joey engine, some even down to Yugi 2.0 (Yugi updated by the Kaiba Engine)

Structure of the file follows the list_card.txt card list, each card's status is defined by a 4 number string without any breaks or spaces between cards and has the following syntax

* 00 00 - Fully disabled
* 01 00 - Featured in Yugi only
* 02 00 - Featured in Kaiba only
* 03 00 - Featured in Yugi and Kaiba
* 04 00 - Featured in Joey only
* 05 00 - Featured in Yugi and Joey
* 06 00 - Featured in Kaiba and Joey
* 07 00 - Featured in all games.

It is also interesting to note that AI decks can use cards regardless of their status in this list, the only important thing is the engine's ability to properly execute the card's effect.

Notes on card functionality
In general, vanilla monsters have no problems and most effect cards will work in all three games (if Yugi 2.0 is presumed) but even with the upgrade of the Kaiba engine, Yugi 2.0 will crash on all banishing effects. That can be fixed however by adding the required files for banishing animation, field element and list to Yugi mimicking the same functionality in Kaiba. That will enable all banish effect in Yugi (except for the banish sound, even if it's put in the correct folder, the game doesn't play it)

Effects that require the selection of attribute or type will not work in Yugi 2.0 or Kaiba. It seems neither of those games shipped with the mechanics implemented in the engine.

Various other effects also do not work at all or have various states of incomplete animations/effects in Yugi 2.0 and Kaiba. A good example of what I mean is Dragonic Attack. It can be equipped only to a Warrior-type, it does give the boost however the effect of changing the Warrior monster into a Dragon causes the card to self-destruct. Dark Necrofear has his full effect but the equipping animation is bugged and it ends up being invisible in your s/t zone.

This is the current list of them done by ingame testing:
* Fusion Gate
* Magic-Arm Shield
* Morphing Jar 2
* Chosen One
* Magical Hats
* Cold Wave
* Dragonic Attack
* Earthshaker
* Fire Sorcerer
* DNA Surgery
* Ground Collapse
* Inspection
* Appropriate
* Forced Requisition
* Parasite Paracide
* Dimensionhole
* The Regulation of Tribe
* Scroll of Bewitchment
* Prohibition
* Shift
* Rigorous Reaver
* Major Riot
* Sword Hunter
* Multiply
* Dark Necrofear

Working but*
* Card of Safe Return (But triggers for both graveyards)
* Jam Breeding Machine (But prevents tribute setting)
* Bazoo the Soul-Eater (Working as it should but the in game query says "opponent's" instead of "your" graveyard so the card is functional but the ingame dialogue isn't correct)
* Dark Magic Curtain (But also prevents setting monsters)
* Kycoo the Ghost Destroyer (Removes only monsters, that is the appropriate effect but the description of the card sticks with the first TCG mistranslation of removing any card, I would consider it fully functional with an error in the effect description)
* Tornado Bird (Effect works, but the effect dialogue is wrong)

## card_pass.bin (unused)
Contains [passcodes](https://yugioh.fandom.com/wiki/Passcode) to enable cards by entering those. 4 bytes (INT) per card. The hex value as decimal number is the password. This file is unused in all three Y/K/J versions. But, it seems, that it was planned at the time of development. For more info, visit the Cut content page.

## card_prop.bin
`TODO: describe and explain the structure as text.`
>For raw datastructure implementation click [here.](https://github.com/derplayer/OpenJoey/blob/master/src/system/cards/CBinSystem.h#L92)

Contains all the card properties like ATK, DEF, TYPE, etc. `4 bytes` per card entry.

## card_sort###.bin
This file is related to the card sorting in Deck editor and Card list. All three games seem to have native capability to sort cards by ATK/DEF values, attribute, type...etc which is reflected by cards being properly sorted by those values even after you completely change their stats. Names however are a completely different thing and this file defines their sorting by names in all available languages in the game. 

## dlg_indx###.bin
Contains pointer table to the dlg_text###.bin strings. Every pointer is 4 bytes long.

## dlg_text###.bin
Contains dialog popup strings (`like when you tribute summon`) in (cp-1252) encoding. Japanese variant is encoded in SJIS.
Strings are null terminated. - `0x00`
Line break seems to be double null terminator - `0x0000`
Pointers for every string are in the matching `dlg_text###.bin` file, so it's all a bit redundant.

# system.dat
You can use decode_save on a system.dat file. On the resulting byte array, card data is at 0x14 + card_id * 2. The first byte of a card is the number of copies you have of that card. I don't know about the second byte but the second bit of the second byte determines if the card is marked as "new" or not.
[Proof of concept by ideka](https://gist.github.com/ideka/af4bc83f6dceac7d8314e18e83f69499)

# Hardcoded effects in EXE
* Forbidden & Limited Banlist - [https://www.youtube.com/watch?v=yCyuiQWeIhI](https://www.youtube.com/watch?v=yCyuiQWeIhI)
* Card effect code
* and more...

# YGA File Format

## HEADER
* 0x00-04 = Identifier (79 67 61 00) -Pretty Much Ignored by Yugi
* 0x04-08 = Width in Pixel
* 0x08-0C = Height in Pixel
* 0x0C-10 = Compressed or Not Compressed Flip (00 or 01)
* 0x10-14 = Uncompressed Size (Width * Height * 4 Bytes per Pixel)
* 0x14-18 = Compressed size
  
## NOTES
- Assuming 4 Channel Image Format (RGBA)
- LZSS compression (code in repo for decompression)`

# YaneSDK engine gfx effects

## YaneSDK sdk examples

https://github.com/derplayer/YuGiOh-PoC-ModTools/assets/18738917/d9672ca9-1298-45f0-a990-988051ed7952

## Power of Chaos

https://github.com/derplayer/YuGiOh-PoC-ModTools/assets/18738917/a3ac14e9-287d-4599-bb3a-7a1f953738c2

https://github.com/derplayer/YuGiOh-PoC-ModTools/assets/18738917/30e6de13-99a2-4f07-b531-8a5483483a6f





