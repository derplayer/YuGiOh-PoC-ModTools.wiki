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





