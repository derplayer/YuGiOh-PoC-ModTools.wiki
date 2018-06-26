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