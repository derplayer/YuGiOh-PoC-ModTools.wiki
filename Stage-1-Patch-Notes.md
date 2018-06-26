################### Patch List ###################

//DDraw Init Resolution Patch
(Render RES Y) 00011361/00011362 --> 58 02 (600) --> Our Y Resolution || D0 02 (720) or 00 03 (768)
(Render RES X) 00011369/0001136A --> 20 03 (800) --> Our X Resolution || 00 05 (1280)

//Masterpatch for Resolution (Beta)	
//From
68 58 02 00 00 68 20 03 00 00
//To
68 00 03 00 00 68 00 05 00 00
		
//Resolution Effects fix
(Effect Activator End Point for Top Right Corner) 	24D65/6 --> 00 05 (1280)
(Effect Activator End Point for Mid Right Corner)	24D9B/C --> 00 05 (1280)
(Effect Activator End Point for Down Right Corner) 	24DA3/4 --> 00 03 (768)

			//Effect Dependencies (included in masterpatch, OLD):
			//24C8B/C --> 00 05 (1280)(Activator?)
			//24CCE/F --> 00 05 (1280)(Effect X)

//Window Rect FIX (For moveable Windows Rects)
3E54D/E  -> 00 05 (1280 X)
3E579/A  -> 00 03 (768 Y)

//Minigame at start Fix
//Todo: Y-Fix? (tried but didnt worked from code...at least for 600 value for Y)

			5EC5F/60 -> 00 05 (1280 X) (Optional) 
			5ED5F/60 -> 00 05 (1280 X) (Optional)
			
5F3D1/2  -> 00 05 (1280 X) right top lines
5F3F3/4  -> 00 05 (1280 X) left bottom lines
5F580/1  -> 00 05 (1280 X) important gfx Fix for Yanken
60785/6  -> 00 05 (1280 X) Fix for Click Range (Yanken)

//TODO: Y-fix in range 45F580 (ASM)

//Patch for Choose Zone (Deck Fix)
1E849/A -> 00 03