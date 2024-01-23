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
`wip...`

_**WARNING**_

The specifications described here apply to files that are ALREADY decompressed! By default, the BIN/TXT are compressed, so when you use extracted files from other mods, be aware that they are not always decompressed, because the tools weren't there yet at the time.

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
`TODO: Put the infos from the discussion thread here.` [Link](https://github.com/derplayer/YuGiOh-PoC-ModTools/discussions/3) 

## card_pass.bin
`TODO: UNKNOWN`

## card_prop.bin
`TODO: describe the structure fully`

Contains all the card properties like ATK, DEF, TYPE, etc. `4 bytes` per card entry.

## card_sort###.bin
`TODO: UNKNOWN, could be flags related to sorting in deck edit`

## dlg_indx###.bin
Contains pointer table to the dlg_text###.bin strings. Every pointer is 4 bytes long.

## dlg_text###.bin
Contains dialog popup strings (`like when you tribute summon`) in (cp-1252) encoding. Japanese variant is encoded in SJIS.
Strings are null terminated. - `0x00`
Line break seems to be double null terminator - `0x0000`
Pointers for every string are in the matching `dlg_text###.bin` file, so it's all a bit redundant.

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





