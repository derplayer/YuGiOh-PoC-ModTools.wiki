# Info
All patches and addresses here are only meant to be used on the JTP v1.1 GER exe by Genesis!

# Stage 1

**DDraw Init Resolution Patch**

(Render RES Y)
`00011361/00011362 --> 58 02 (600) --> D0 02 (720) or 00 03 (768)`

(Render RES X)
`00011369/0001136A --> 20 03 (800) --> 00 05 (1280)`

Masterpatch for Resolution (Beta)	
From:
`68 58 02 00 00 68 20 03 00 00`

To:
`68 00 03 00 00 68 00 05 00 00`

**Resolution Effects fix**
(Effect Activator End Point for Top Right Corner)
24D65/6 --> 00 05 (1280)

**(Effect Activator End Point for Mid Right Corner)**
24D9B/C --> 00 05 (1280)

**(Effect Activator End Point for Down Right Corner)**
24DA3/4 --> 00 03 (768)

**Effect Dependencies (included in masterpatch, OLD):**
//24C8B/C --> 00 05 (1280)(Activator?)
//24CCE/F --> 00 05 (1280)(Effect X)

**Window Rect FIX (For moveable Windows Rects)**
3E54D/E  -> 00 05 (1280 X)
3E579/A  -> 00 03 (768 Y)

**//Minigame at start Fix**
**//Todo: Y-Fix? (tried but didnt worked from code...at least for 600 value for Y)**
5EC5F/60 -> 00 05 (1280 X) (Optional) 
5ED5F/60 -> 00 05 (1280 X) (Optional)
	
5F3D1/2  -> 00 05 (1280 X) right top lines
5F3F3/4  -> 00 05 (1280 X) left bottom lines
5F580/1  -> 00 05 (1280 X) important gfx Fix for Yanken
60785/6  -> 00 05 (1280 X) Fix for Click Range (Yanken)

_//TODO: Y-fix in range 45F580 (ASM)_

**//Patch for Choose Zone (Deck Fix)**
1E849/A -> 00 03

# Stage 2
Phase 2 (Single Playfield Cards)
// (?) means example example value can/is different

	1DB5B0/1 - My Deck (The stack) Position X -> F802 -> B304
	1DB5B4/5 - My Deck (The stack) Position Y -> CC01 -> 6002

	1DB5C0/1 - My graveyard Pos X -> C904(?) (prepatched val) -> B904
	1DB5C4/5 - My graveyard Pos Y -> 6E01    (prepatched val) -> B801

	1DB5D0/1 - My Fusion deck Position X -> 1C 01 -> 34 01
	1DB5D4/5 - My Fusion deck Position Y -> 98 02 -> 97 02

	1DB5E0/1 - My Field-Effect Position X -> 1E 01 -> 34 01
	1DB5E4/5 - My Field-Effect Position Y -> 61 01 -> F8 01
	
	1DB608/9 - My Hand Deck Position X -> 0D02 -> F802
	1DB60C/D - My Hand Deck Position Y -> 5802 -> 1803

	1DB608/9 - X Position of Our Card Deck - def 0D 02(?) -> F6 02
	1DB60C/D - Y Position of Our Card Deck - def 58 02(?) -> 18 03
	
//**********Enemy**********
	
	1DB5B8/9 - Genger Deck Pos X -> 2201 -> 3E 01
	1DB5BC/D - Genger Deck Pos Y -> 5F00 -> AF 00

	1DB5C8/9 - Enemy graveyard Pos X -> 22 01 -> 36 01
	1DB5CC/D - Enemy graveyard Pos Y -> EA 00 -> 45 01

	1DB5D8/9 - Enemy Fusion deck Position X -> FE 02 -> B9 04
	1DB5DC/D - Enemy Fusion deck Position Y -> 8C 00 -> 69 00
	
	1DB5E8/9 - Enemy Field-Effect Position X -> FE 02 -> B9 04
	1DB5EC/D - Enemy Field-Effect Position Y -> EC 00 -> 08 01
	
	1DB610/1 - Enemy Hand Deck Position X -> 0D02 -> F802
	1DB614/5 - Enemy Hand Deck Position Y -> 00000000 -> E7FFFFFF (4 BYTE!)
	
//Phase 2.5 (Deck)

	1DB560/1 - Monster 1 X axis - def 71 01 -> E8 01
	1DB564/5 - Monster 1 Y axis - def 60 01 -> D5 01

	1DB568/9 - Monster 2 X axis - def BF 01 -> 6F 02
	1DB56C/D - Monster 2 Y axis - def 60 01 -> D5 01

	1DB570/1 - Monster 3 X axis - def 0D 02 -> F6 02
	1DB574/5 - Monster 3 Y axis - def 60 01 -> D5 01

	1DB578/9 - Monster 4 X axis - def 5B 02 -> 7D 03
	1DB57C/D - Monster 4 Y axis - def 60 01 -> D5 01

	1DB580/1 - Monster 5 X axis - def A9 02 -> 04 04
	1DB584/5 - Monster 5 Y axis - def 60 01 -> D5 01
	
	//Magic and Trapcards from uns
	1DB510/1 - Magic card 1 X axis - def 71 01 -> E8 01
	1DB514/5 - Magic card 1 Y axis - def 98 02 -> 74 02 (?)
		
	1DB518/9 - Magic card 2 X axis - def BF 01 -> 6F 02
	1DB51C/D - Magic card 2 Y axis - def 98 02 -> 74 02 (?)

	1DB520/1 - Magic card 3 X axis - def 0D 02 -> F6 02
	1DB524/5 - Magic card 3 Y axis - def 98 02 -> 74 02 (?)

	1DB528/9 - Magic card 4 X axis - def 5B 02 -> 7D 03
	1DB52C/D - Magic card 4 Y axis - def 98 02 -> 74 02 (?)

	1DB530/1 - Magic card 5 X axis - def A9 02 -> 04 04
	1DB534/5 - Magic card 5 Y axis - def 98 02 -> 74 02 (?)
	
//*********Enemy***********
	
	//Monster from Enemy on the Field
	1DB588/9 - Monster 1 X axis - def A9 02 -> E8 01
	1DB58C/D - Monster 1 Y axis - def F8 00 -> 2B 01

	1DB590/1 - Monster 2 X axis - def 5B 02 -> 6F 02
	1DB594/5 - Monster 2 Y axis - def F8 00 -> 2B 01

	1DB598/9 - Monster 3 X axis - def 0D 02 -> F6 02
	1DB59C/D - Monster 3 Y axis - def F8 00 -> 2B 01

	1DB5A0/1 - Monster 4 X axis - def BF 01 -> 7D 03
	1DB5A4/5 - Monster 4 Y axis - def F8 00 -> 2B 01

	1DB5A8/9 - Monster 5 X axis - def 71 01 -> 04 04
	1DB5AC/D - Monster 5 Y axis - def F8 00 -> 2B 01

	//Magic and Trapcards from Enemy
	1DB538/9 - Magic card 1 X axis - def A9 02 -> E8 01
	1DB53C/D - Magic card 1 Y axis - def 8C 00 (prepatched?)

	1DB540/1 - Magic card 2 X axis - def 5B 02 -> 6F 02
	1DB544/5 - Magic card 2 Y axis - def 8C 00 (prepatched?)

	1DB548/9 - Magic card 3 X axis - def 0D 02 -> F6 02
	1DB54C/D - Magic card 3 Y axis - def 8C 00 (prepatched?)

	1DB550/1 - Magic card 4 X axis - def BF 01 -> 7D 03
	1DB554/5 - Magic card 4 Y axis - def 8C 00 (prepatched?)

	1DB558/9 - Magic card 5 X axis - def 71 01 -> 04 04
	1DB55C/D - Magic card 5 Y axis - def 8C 00 (prepatched?)

# Stage 3 (unfinished)


##### Deck Editor #####
//Most of the values do not represent actual pixel offsets
//so it could be that those are not the right values
//but it just works™



  joey_pc_final_edit.exe+6EAA4 - 81 C1 D3010000        - add ecx,000001D3 { 467 }
  joey_pc_final_edit.exe+6EAB9 - C7 44 24 24 58020000  - mov [esp+24],00000258 { 600 }
    -glitches when reducing size (somekind of drawing panel or somethin)

  joey_pc_final_edit.exe+6EA5F - 83 E0 64              - and eax,64 { 100 }
  joey_pc_final_edit.exe+6EA67 - 83 C0 9C              - add eax,-64 { 156 }
    -controls deck card movement kinda

  0x05F33A8 
    -0046D2EC - A3 A8335F00 - mov [005F33A8],eax
    -joey_pc_final_edit.exe+6D2C7 - 81 F9 80000000        - cmp ecx,00000080 { 128 }
      -Animation Offset of card list window horizontal
    -joey_pc_final_edit.exe+6D2CF - B9 80000000           - mov ecx,00000080 { 128 } 
      -Offset of card list window horizontal
      -The card list window offset will drag the close button and the card list with it 
    joey_pc_final_edit.exe+6DFD2 - 81 C1 A8020000        - add ecx,000002A8 { 680 }
      -Offset of the card list window without the cards moving and spoopy
    
  joey_pc_final_edit.exe+6D2AA - 3D 00010000           - cmp eax,00000100 { 256 }
    -Animation Offset of the filter button box from the card list vertical
  joey_pc_final_edit.exe+6D2B7 - C7 85 04010000 00010000 - mov [ebp+00000104],00000100 { 256 }
    -Offset of the filter button box from the card list vertical
  
  joey_pc_final_edit.exe+6D29F - 83 C2 19              - add edx,19 { 25 }
    -Animation Opening Speed of card list
  joey_pc_final_edit.exe+6D27C - 83 C1 E7              - add ecx,-19 { 231 }
    -Animation Closing Speed of card list
  
  joey_pc_final_edit.exe+6D2F7 - 3D 80000000           - cmp eax,00000080 { 128 }
    -Close Button of card list Animation Offset when opend horizontal
  joey_pc_final_edit.exe+6D2FE - B8 80000000           - mov eax,00000080 { 128 }
    -Close Button of card list Offset when opend horizontal
  joey_pc_final_edit.exe+6D330 - 83 C2 64              - add edx,64 { 100 }
    -Is also moving close button of card list but for both opend or closed horizontal
  
  joey_pc_final_edit.exe+6D355 - 81 F9 80000000        - cmp ecx,00000080 { 128 }
    -Is the offset of the filter buttons horizontal for animation
  joey_pc_final_edit.exe+6D35D - B9 80000000           - mov ecx,00000080 { 128 }
    -Is the offset of the filter buttons horizontal
  joey_pc_final_edit.exe+6E019 - 68 6C020000           - push 0000026C { 620 }
    -Is the offset of the filter buttons horizontal but again spoopy cause only moving image
  
  joey_pc_final_edit.exe+6DFEF - 83 C0 80              - add eax,-80 { 128 }
    -Is the offset of the filter buttons vertical
  joey_pc_final_edit.exe+6E015 - 83 E8 27              - sub eax,27 { 39 }
    -Is the offset of the filter buttons vertical only image
  
  joey_pc_final_edit.exe+6D3BE - 3D 80000000           - cmp eax,00000080 { 128 }
    -Is the special filter button with the icon horizontal offset for animation
  joey_pc_final_edit.exe+6D3C5 - B8 80000000           - mov eax,00000080 { 128 }
    -Is the special filter button with the icon horizontal offset
  joey_pc_final_edit.exe+6D3D9 - BA 42030000           - mov edx,00000342 { 834 }
    -is the special filter button icon horizontal offset
  
  joey_pc_final_edit.exe+6D4D1 - 3D 80000000           - cmp eax,00000080 { 128 }
    -Filter Text bubble animation speed
  joey_pc_final_edit.exe+6D4E2 - 3D 80000000           - cmp eax,00000080 { 128 }
    -weird shit no animation at lower value
  joey_pc_final_edit.exe+6D4E9 - B8 80000000           - mov eax,00000080 { 128 }
    -animation speed glitch

# Misc/Other
Speedy FPS Speedhack int
`11FE8/9 -> 3C (60) to value 124 (fps) for example`

`0044DFCB - Mouseposition (when mouseover over something selectable)`
`0048005B - Actual Mouse Position X`
`00480070 - Actual Mouse Position Y`

`7547608C - Upper Health Bar?`
`0045C910 - Spawn a Card Subroutine`
`0045C6D0 - Card SET...(?)`

# Cheatengine
[jtp_1_1.zip](https://github.com/derplayer/YuGiOh-PoC-ModTools/files/13977209/jtp_1_1.zip)

# Table
| Instruction Offset (EXE) | Byte Code Value Offset (EXE) | Instruction Offset (RAM) | Byte Code Value Offset (RAM) | Instruction                  | Byte Code               | Default Value | Length (Bytes) | Description                                                                    | Status  |
|--------------------------|------------------------------|--------------------------|------------------------------|------------------------------|-------------------------|---------------|----------------|--------------------------------------------------------------------------------|---------|
| 00066A40                 | 00066A42                     | 00466A40                 | 00466A42                     | add ebp, 37                  | 83 C5 37                | 0x37          | 1              | Card list vertical spacing card image                                          | OK      |
| 0006C607                 | 0006C609                     | 0046C607                 | 0046C609                     | add esi, 37                  | 83 C6 37                | 0x37          | 1              | Card list vertical spacing element symbols                                     | OK      |
| 0006C610                 | 0006C612                     | 0046C610                 | 0046C612                     | cmp esi, 00000226            | 81 FE 26020000          | 0x00000226    | 4              | Card list vertical spacing element symbols (Count * Vertical Spacing)          | OK      |
| 0006D27C                 | 0006D27E                     | 0046D27C                 | 0046D27E                     | add ecx, -19                 | 83 C1 E7                | 0xE7          | 1              | Animation closing speed of card list (higher = faster)                         | OK      |
| 0006D29F                 | 0006D2A1                     | 0046D29F                 | 0046D2A1                     | add edx, 19                  | 83 C2 19                | 0x19          | 1              | Animation opening speed of card list (higher = faster)                         | OK      |
| 0006D2AA                 | 0006D2AB                     | 0046D2AA                 | 0046D2AB                     | cmp eax, 00000100            | 3D 00010000             | 0x00000100    | 4              | Offset of card list filter box vertical for animation loop                     | OK      |
| 0006D2B7                 | 0006D2BD                     | 0046D2B7                 | 0046D2BD                     | mov [ebp+00000104], 00000100 | C7 85 04010000 00010000 | 0x00000100    | 4              | Offset of card list filter box vertical                                        | OK      |
| 0006D2C7                 | 0006D2C9                     | 0046D2C7                 | 0046D2C9                     | cmp ecx, 00000080            | 81 F9 80000000          | 0x00000080    | 4              | Offset of card list window horizontal for animation loop                       | OK      |
| 0006D2CF                 | 0006D2D0                     | 0046D2CF                 | 0046D2D0                     | mov ecx, 00000080            | B9 80000000             | 0x00000080    | 4              | Offset of card list window horizontal                                          | OK      |
| 0006D2F7                 | 0006D2F8                     | 0046D2F7                 | 0046D2F8                     | cmp eax, 00000080            | 3D 80000000             | 0x00000080    | 4              | Offset of close button from card list opend horizontal for  animation loop     | OK      |
| 0006D2FE                 | 0006D2FF                     | 0046D2FE                 | 0046D2FF                     | mov eax, 00000080            | B8 80000000             | 0x00000080    | 4              | Offset of close button from card list opend horizontal                         | OK      |
| 0006D330                 | 0006D332                     | 0046D330                 | 0046D332                     | add edx, 64                  | 83 C2 64                | 0x64          | 1              | Offset of close button from card list open/closed horizontal                   | OK      |
| 0006D355                 | 0006D357                     | 0046D355                 | 0046D357                     | cmp ecx, 00000080            | 81 F9 80000000          | 0x00000080    | 4              | Offset of filter buttons from card list horizontal for animation loop          | OK      |
| 0006D35D                 | 0006D35E                     | 0046D35D                 | 0046D35E                     | mov ecx, 00000080            | B9 80000000             | 0x00000080    | 4              | Offset of filter buttons from card list horizontal                             | OK      |
| 0006D3BE                 | 0006D3BF                     | 0046D3BE                 | 0046D3BF                     | cmp eax, 00000080            | 3D 80000000             | 0x00000080    | 4              | Offset of filter button with icon from card list horizontal for animation loop | OK      |
| 0006D3C5                 | 0006D3C6                     | 0046D3C5                 | 0046D3C6                     | mov eax, 00000080            | B8 80000000             | 0x00000080    | 4              | Offset of filter button with icon from card list horizontal                    | OK      |
| 0006D3D9                 | 0006D3DA                     | 0046D3D9                 | 0046D3DA                     | mov edx, 00000342            | BA 42030000             | 0x00000342    | 4              | Offset of filter button with icon from card list horizontal just the icon      | Useless |
| 0006D704                 | 0006D705                     | 0046D704                 | 0046D705                     | mov eax, 0000000A            | B8 0A000000             | 0x0000000A    | 4              | Count of card list card image                                                  | OK      |
| 0006DD20                 | 0006DD22                     | 0046DD20                 | 0046DD22                     | add edi, 37                  | 83 C7 37                | 0x37          | 1              | Card list vertical spacing ATK/DFS when closed                                 | OK      |
| 0006DD75                 | 0006DD76                     | 0046DD75                 | 0046DD76                     | mov ecx, 0000000A            | B9 0A000000             | 0x0000000A    | 4              | Count of card list card text, element symbol and attack/defense                | OK      |
| 0006DF2E                 | 0006DF30                     | 0046DF2E                 | 0046DF30                     | add ebx, 37                  | 83 C3 37                | 0x37          | 1              | Card list vertical spacing card text                                           | OK      |
| 0006DFD2                 | 0006DFD4                     | 0046DFD2                 | 0046DFD4                     | add ecx, 000002A8            | 81 C1 A8020000          | 0x000002A8    | 4              | Offset of card list window horizontal without the cards moving                 | Spoopy  |
| 0006DFEF                 | 0006DFF1                     | 0046DFEF                 | 0046DFF1                     | add eax, -80                 | 83 C0 80                | 0x80          | 1              | Offset of filter buttons background from card list vertical                    | OK      |
| 0006E015                 | 0006E017                     | 0046E015                 | 0046E017                     | sub eax, 27                  | 83 E8 27                | 0x27          | 1              | Offset of filter buttons background from card list vertical                    | OK      |
| 0006E019                 | 0006E01A                     | 0046E019                 | 0046E01A                     | push 0000026C                | 68 6C020000             | 0x0000026C    | 4              | Offset of filter buttons background from card list horizontal                  | OK      |
| 0006E06A                 | 0006E06B                     | 0046E06A                 | 0046E06B                     | push 00                      | 6A 00                   | 0x00          | 1              | Offset of card list scrollbar background vertical                              | OK      |
| 0006E070                 | 0006E071                     | 0046E070                 | 0046E071                     | push 000002FF                | 68 FF020000             | 0x000002FF    | 4              | Offset of card list scrollbar background horizontal                            | OK      |
| 0006E0B2                 | 0006E0B3                     | 0046E0B2                 | 0046E0B3                     | mov edx, 0000000A            | BA 06000000             | 0x0000000A    | 4              | Count of card list card count text and banned symbol                           | OK      |
| 0006E10C                 | 0006E10E                     | 0046E10C                 | 0046E10E                     | add ecx, 37                  | 83 C1 37                | 0x37          | 1              | Card list vertical spacing card count text                                     | OK      |
| 0006E2C6                 | 0006E2C9                     | 0046E2C6                 | 0046E2C9                     | mov [esi+4C], 000001D2       | C7 46 4C D2010000       | 0x000001D2    | 4              | Offset of card list scrollbar vertical size                                    | OK      |
| 0006E2EB                 | 0006E2EE                     | 0046E2EB                 | 0046E2EE                     | mov [esi+14], 00000307       | C7 46 14 07030000       | 0x00000307    | 4              | Offset of card list scrollbar horizontal                                       | OK      |
| 0006E2F2                 | 0006E2F5                     | 0046E2F2                 | 0046E2F5                     | mov [esi+1C], 00000032       | C7 46 1C 32000000       | 0x00000032    | 4              | Offset of card list scrollbar vertical                                         | OK      |
| 0006EA5F                 | 0006EA61                     | 0046EA5F                 | 0046EA61                     | and eax, 64                  | 83 E0 64                | 0x64          | 1              | Offset of cards in deck when card list closed                                  | OK      |
| 0006EA67                 | 0006EA69                     | 0046EA67                 | 0046EA69                     | add eax, -64                 | 83 C0 9C                | 0x97          | 1              | Offset of cards in deck when card list opened                                  | OK      |
| 0006EAA4                 | 0006EAA6                     | 0046EAA4                 | 0046EAA6                     | add ecx, 000001D3            | 81 C1 D3010000          | 0x000001D3    | 4              | Drawing Panel Width                                                            | Spoopy  |
| 0006EAB9                 | 0006EABD                     | 0046EAB9                 | 0046EABD                     | mov [esp+24], 00000258       | C7 44 24 24 58020000    | 0x00000258    | 4              | Drawing Panel Height                                                           | Spoopy  |
| 000664FA                 | 000664FB                     | 004664FA                 | 004664FB                     | mov esi, 0000000A            | BE 0A000000             | 0x0000000A    | 4              | Minimum horizontal card spacing of deck                                        | OK      |
| 00066518                 | 00066519                     | 00466518                 | 00466519                     | mov esi, 0000000A            | BE 0A000000             | 0x0000000A    | 4              | Minimum horizontal card spacing of side deck                                   | OK      |
| 00066549                 | 0006654A                     | 00466549                 | 0046654A                     | mov esi, 0000000A            | BE 0A000000             | 0x0000000A    | 4              | Minimum horizontal card spacing of fusion deck                                 | OK      |
| FFFFC00000               | FFFFC00000                   |                          |                              |                              |                         |               |                |                                                                                |         |
| FFFFC00000               | FFFFC00000                   |                          |                              |                              |                         |               |                |                                                                                |         |
| FFFFC00000               | FFFFC00000                   |                          |                              |                              |                         |               |                |                                                                                |         |
| FFFFC00000               | FFFFC00000                   |                          |                              |                              |                         |               |                |                                                                                |         |
| FFFFC00000               | FFFFC00000                   |                          |                              |                              |                         |               |                |                                                                                |         |
| FFFFC00000               | FFFFC00000                   |                          |                              |                              |                         |               |                |                                                                                |         |
| FFFFC00000               | FFFFC00000                   |                          |                              |                              |                         |               |                |                                                                                |         |