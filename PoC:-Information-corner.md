### Documentation of Folder Structure in data.dat/J ###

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

### BIN/TXT files
TODO, wip...

#### list_card.txt
Not in the bin folder (`data\card\list_card.txt`) but contains data from the binaries and assigns information.
The commented out data is unused, was used probably at development just to look up faster stuff.
The file assigns a card image to the "Internal ID" from `card_intid.bin`. Starts at ID `0000` and ends at ID `1114` in JTP.

Example entry (Card Name, Internal Card ID, Card ID, Card graphic filename):
```
//	Slime Token
//	1114:[1923]
token_sl.bmp
```

#### card_desc###.bin
Contains card description strings in (cp-1252) encoding. Japanese variant is encoded in SJIS.
Strings are null terminated. - `0x00`
Line break seems to be double null terminator - `0x0000`

#### card_id.bin
Contains the "real" card ID as a decimal number. 2 bytes long and unsigned. The ID is probably how the card was internal tracked in databases between all games?
`Mystical Elf` as example has the ID `0001`, but the real ID is `0842`. The ID also appears in list_card.txt.
```
//	Mystical Elf
//	0842:[0001]
SDY001.bmp
```
The first entry value of the file is `65535 - 0xFFFF`, because it's a dummy entry used for the backside graphic of the card. 

#### card_indx###
#### card_intid.bin
#### card_name###.bin
#### card_pack.bin
#### card_pass.bin
#### card_prop.bin
#### card_sort###.bin
#### dlg_indx###.bin
#### dlg_text###.bin

### YGA File Format

#### HEADER
* 0x00-04 = Identifier (79 67 61 00) -Pretty Much Ignored by Yugi
* 0x04-08 = Width in Pixel
* 0x08-0C = Height in Pixel
* 0x0C-10 = Compressed or Not Compressed Flip (00 or 01)
* 0x10-14 = Uncompressed Size (Width * Height * 4 Bytes per Pixel)
* 0x14-18 = Compressed size
  
#### NOTES
- Assuming 4 Channel Image Format (RGBA)
- LZSS compression (code in repo for decompression)`

### YaneSDK engine gfx effects

#### YaneSDK sdk examples

https://github.com/derplayer/YuGiOh-PoC-ModTools/assets/18738917/d9672ca9-1298-45f0-a990-988051ed7952

#### Power of Chaos

https://github.com/derplayer/YuGiOh-PoC-ModTools/assets/18738917/a3ac14e9-287d-4599-bb3a-7a1f953738c2

https://github.com/derplayer/YuGiOh-PoC-ModTools/assets/18738917/30e6de13-99a2-4f07-b531-8a5483483a6f





