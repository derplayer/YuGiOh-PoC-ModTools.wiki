This tool supports extraction of "Yu-Gi-Oh! Online" *.dat Files. The compile time of the "SHOUNEN JUMP Preview of Yu-Gi-Oh! Online" and "Yu-Gi-Oh! Power of Chaos - Joey the Passion" is just 1 month apart. They share the same codebase, but have disabled the CPU duel code/assets and reworked the LAN mode into full online infrastructure. Or the other way around (they ripped apart Yu-Gi-Oh! Online and hacked together a LAN IP mode). The "Yu-Gi-Oh! Online" executable still has references to files, that don't exist anymore, but still do in "Joey the Passion". It has also intact CPU ai code, but not referenced anymore and removed in 2005+ builds (and then re-added back in YGO2).

Also Power of Chaos v1/v2 engine is in reality the [yaneSDK engine. ](https://tetris.wiki/YaneuraoGameScript_2000)

[Check out the archive for available installer here!](https://archive.org/details/yu-gi-oh-online-archive)

* Yu-Gi-Oh! Online is 100% supported.
* Yu-Gi-Oh! Online: Duel Evolution is ~75% supported. (no support for flash files)
* Yu-Gi-Oh! Online: Duel Accelerator is not supported (yet?, they are about ~10% similar).

Yu-Gi-Oh! Online: Duel Evolution is a major engine upgrade, but the core codebase and networking is still the same.
Its the best version for reserve engineering, because it is full of debug stuff and feature rich. But barely any client installer survived.

Yu-Gi-Oh! Online: Duel Accelerator is far apart from the older entries. The engine was rewritten with the help of the opensource engine [Irrlicht Engine](https://irrlicht.sourceforge.io/). "easyMultiPlay" lib(?) is used for network communication.

[The page is outdated, i moved it over to lostmedia for better visibility.](https://lostmediawiki.com/Yu-Gi-Oh_Online_(partially_found_defunct_online_game;_2004-2012))

***
...
***

## Version table of known full client builds
> The game updater was capable of downloading incremental updates, this is a full client list. They contain the incremental updates as separate files (but not the executable). Sometimes the updates were merged together by KONAMI, when the file count grew too big over the time.

### List of full client releases (YGO1):
* (CD ONLY) Yu-Gi-Oh! ONLINE 2004-09 (US Shounen Jump preview)
* (DAMAGED) Yu-Gi-Oh! ONLINE 2004-12 (dump damaged)
* (CD ONLY) Yu-Gi-Oh! ONLINE 2005-01
* (Missing) Yu-Gi-Oh! ONLINE 20050121_01.exe (EU open beta start)
* (Missing) Yu-Gi-Oh! ONLINE 20050201_01.exe
* (CD ONLY) Yu-Gi-Oh! ONLINE 2005-03
* (ONLINE)  Yu-Gi-Oh! ONLINE 20050410_01.exe (also sometimes named "ygo20050410_01.exe", 2005-04 update is merged together with 2005-03 update)
* (Missing) Yu-Gi-Oh! ONLINE 20050410_01j.exe (Separate japanese client)
* (CD ONLY) Yu-Gi-Oh! ONLINE 2004-06
* (Missing) Yu-Gi-Oh! ONLINE 20050824_01.exe
* (Missing) Yu-Gi-Oh! ONLINE 20050824_01j.exe (Separate japanese client)
* (Missing) Yu-Gi-Oh! ONLINE 20051020_01.exe
* (Missing) Yu-Gi-Oh! ONLINE 20051020_01j.exe (Separate japanese client)
* (CD ONLY) Yu-Gi-Oh! ONLINE 2005-11 (ALL UPDATE MERGED, Phase 2)
* (Missing) yugioh_korea20051107.exe (Separate korean client, also named 유희왕온라인20051107.exe)
* (Missing) Yu-Gi-Oh! ONLINE incremental updates from 2005-12 to 2006-12

### List of full client releases (YGO2):
* yo2setup_061213_e.exe (Betatest start, sometimes named yo2setup_1213_e.exe, contains debug stuff in EXE/TestData.dat, "release.2006.10.10.001")
* (Missing) yo2setup_061228_e.exe (Beta)
* (Missing) yo2setup_070221_e.exe
* (Missing) yo2setup_070328_e.exe
* (Missing) yo2setup_20070613v.exe
* (Missing) yo2setup_20080117v.exe (Incomplete dump exists)
* (Missing) yo2setup_20081120v.exe

### List of full client releases (YGO3, Irrlicht engine):
* (Missing) yo3setup_20091218de.exe (DUEL ACCELERATOR BETA START)
* yo3setup_20100709en.exe
* yo3setup_20101015sp.exe
* yo3setup_20110728.exe

### List of incremental updates (YGO1)
> This is incomplete! (built out of known files from CD releases)
* p04092701.dat
* p04110500.dat
* p04121700.dat
* p05012701.dat
* p05022401.dat
* p05030800.dat
* p05040700.dat
* p05053000.dat
* p05062300.dat
* ...?

### List of incremental updates (YGO2)
> I could recover a update list from konami update server api endpoint [(here)](https://web.archive.org/web/20091117054937/http://download.yugioh-online.net:80/yo2/root.txt) up until last update before they switched to YGO3.

| Date     | Time     | Size      | Hash                             | Name          |
| -------- | -------- | --------- | -------------------------------- | ------------- |
| 12/14/06 | 21:27:44 | 137839293 | fc48b50ba1e836c6300ad3f41070bfe8 | p06121402.dat |
| 12/15/06 | 17:06:58 | 1760507   | 704b4b634a2243670d5643aadad78c85 | p06121500.dat |
| 12/21/06 | 14:12:43 | 151029    | 2beece8467f6dcea255d64c3207fdb80 | p06122100.dat |
| 12/29/06 | 10:26:24 | 6961802   | 2ac16aee5fb728eed5819a79c4d89b40 | p06122900.dat |
| 01/11/07 | 11:29:35 | 12571361  | 9e239ebc90cef09f5895d000d3977d46 | p07011100.dat |
| 01/11/07 | 15:15:15 | 3774      | a2bb27381f8d52cbea9136eca2d7c25b | p07011101.dat |
| 01/18/07 | 17:38:22 | 349096    | bc3c890747a45397a72af004f45cef29 | p07011801.dat |
| 02/02/07 | 10:39:53 | 10336117  | 1c41e5300972eff547ae68d1bbdaac08 | p07020200.dat |
| 02/09/07 | 11:50:01 | 6248549   | 0bae8abb9eeabb51ec4aef86ce1b9926 | p07020900.dat |
| 02/16/07 | 11:49:48 | 58725     | 980fa878af09e1b542bee4d71e176ca1 | p07021602.dat |
| 02/23/07 | 10:44:32 | 921465    | 5974d2360c3bbaad825e188ad33e7926 | p07022301.dat |
| 03/01/07 | 16:16:42 | 5432157   | ee32e650f394b9d2fd70b38128e9088b | p07030100.dat |
| 03/05/07 | 22:12:30 | 733387    | 7c615bfd8bfc1776ab2ecc2d3df96679 | p07030500.dat |
| 03/08/07 | 12:29:07 | 133389    | e6d5ec5fdc0bb33b171e6f6ec506e3a2 | p07030800.dat |
| 03/15/07 | 17:01:53 | 1977664   | c46e0682bc26e0ebc3c5bb861ff384cd | p07031502.dat |
| 03/16/07 | 11:31:31 | 7498303   | ee88a90f1b31f62b0e0805372153fa0d | p07031600.dat |
| 03/20/07 | 14:46:01 | 536125    | 2e98b140c323b6aca3a9a76874fb6c3a | p07032002.dat |
| 03/20/07 | 18:47:15 | 9125241   | a560300986cf2c42455d0f2e29b26a57 | p07032003.dat |
| 03/22/07 | 22:17:58 | 286821    | 1142be4aff9646a288cd3641e8e72573 | p07032200.dat |
| 03/29/07 | 21:23:04 | 189498    | 64f9979608e02b737e84ef37b458f2a1 | p07032900.dat |
| 04/06/07 | 11:39:18 | 2866388   | 721eaf5fa949eee541e15828150a224e | p07040600.dat |
| 04/13/07 | 17:11:25 | 1635308   | ea2a9aca9dd472e192b4b1cdfbf35060 | p07041300.dat |
| 04/20/07 | 11:10:38 | 12303149  | 6197d372039d514dacec4e56ef8fa8ba | p07042000.dat |
| 04/27/07 | 11:09:43 | 2872131   | 400f7c2b1203d19e898abf45d4cf07ba | p07042700.dat |
| 04/27/07 | 11:44:31 | 153448    | 73e51bf9fcc6cce5502d7f96c43b8656 | p07042701.dat |
| 05/11/07 | 10:46:17 | 980815    | 83404b764487e185a417850274f004f6 | p07051100.dat |
| 05/24/07 | 12:55:25 | 2353613   | 9ebc2d69feea556b9158810a984deb27 | p07052401.dat |
| 06/01/07 | 11:12:28 | 272238    | a50a10f91105c371870ac50a839acafc | p07060100.dat |
| 06/07/07 | 17:22:53 | 23530213  | 2a09d0a34dcce793f2aa3c43c55b1b95 | p07060700.dat |
| 06/08/07 | 17:25:16 | 16905     | 9d1c2852467872c1985ecace036f28de | p07060701.dat |
| 06/13/07 | 13:35:40 | 339061618 | c9f22dd3f891c76bc0b25252e0aaead6 | p07061300.dat |
| 06/21/07 | 18:38:40 | 10602598  | 85be8df04cc8f5ea538f213dc6b517dc | p07062100.dat |
| 06/25/07 | 11:49:19 | 5208235   | 3fa93aa3d70c0d3058bc7a602a76d442 | p07062500.dat |
| 07/05/07 | 15:04:26 | 12621613  | c8c3a1193d563ab6cb55a9914786d86d | p07070500.dat |
| 07/13/07 | 10:11:08 | 2104254   | 0220da7f69a43fe3f1cc70440bdf48ab | p07071203.dat |
| 07/17/07 | 11:48:03 | 1093811   | bb0eb7631724c11052ab2ee7a71355b0 | p07071700.dat |
| 07/17/07 | 15:45:49 | 1455412   | 0d411f67e7537dda08af68753094557a | p07071702.dat |
| 07/18/07 | 16:14:16 | 1192904   | 8c2605e2a853500a88301860be4762da | p07071800.dat |
| 07/20/07 | 11:20:13 | 1136676   | 5ebd67f67ad2f622c043f94fedf74000 | p07072000.dat |
| 07/27/07 | 10:18:09 | 11444777  | dd5526df321186311c51ba0d6a6f5fa7 | p07072700.dat |
| 07/27/07 | 12:53:47 | 441039    | 861c54a4eb0b5e8d3dc4458cc196e0bc | p07072701.dat |
| 08/16/07 | 14:13:10 | 12207208  | 6d72bd89abd5d1a3afe964af93cbd07a | p07081700.dat |
| 08/23/07 | 11:03:40 | 1281262   | 9157c1febeabc9b6f9a0aaa8e4b6c1f0 | p07082300.dat |
| 08/30/07 | 17:39:34 | 2939994   | 23a427f50c3237580f2dad0a52e1d9b8 | p07083100.dat |
| 09/06/07 | 14:38:29 | 5876867   | e2bbcf207e3ef1299fe7c1c36331b0cd | p07090700.dat |
| 09/12/07 | 13:32:37 | 3656623   | 23cd5d668a8892f720d5b7bd6c5ecf69 | p07091300.dat |
| 09/27/07 | 15:10:29 | 8802371   | 24014d1500fe0792addc9fe3b4757734 | p07092700.dat |
| 10/05/07 | 10:57:17 | 2583443   | 88be0be97ca44a0577c4ee46a195a75c | p07100500.dat |
| 10/11/07 | 21:54:04 | 5594721   | a8d9b395178d8b1ff42e13ba2e73d520 | p07101100.dat |
| 10/12/07 | 20:52:55 | 117994    | e7baa168f3954222ac7e4f0c45558e02 | p07101101.dat |
| 10/18/07 | 18:47:35 | 2168539   | fd5eabdabd517ccafedb879cc8bc98df | p07101800.dat |
| 10/24/07 | 18:52:24 | 175155    | 9b4074b2d1064e1026caa777ce8d478d | p07102400.dat |
| 11/09/07 | 12:24:15 | 6251066   | 3dfb676a2245d89727a2ba8fbdca4c42 | p07110701.dat |
| 11/14/07 | 22:56:49 | 110363    | 1c76d28d11ea713da80e0c4ea9ae713c | p07111400.dat |
| 11/20/07 | 19:52:36 | 10450774  | 698e188aea4f8f0d8817dbce2168b870 | p07112000.dat |
| 11/28/07 | 21:20:23 | 3682595   | 9582df1d00b04769359092fcdd0e6e06 | p07113000.dat |
| 12/05/07 | 19:32:17 | 7990217   | e4986e1ce763819d1c632ae9883d3c6e | p07120500.dat |
| 12/13/07 | 11:38:17 | 6024268   | 12713d0219110d0ab98486d80117be57 | p07121300.dat |
| 12/20/07 | 18:31:21 | 9958852   | fcea76c4d42710ba9f161f82bb717511 | p07122000.dat |
| 12/28/07 | 15:20:17 | 7312856   | 36c1d733828621e192fdf77224cc358b | p08010400.dat |
| 01/10/08 | 10:27:40 | 10964675  | 7ab89456ccf7d2bb6e330634a629acbe | p08011100.dat |
| 01/11/08 | 11:37:23 | 105329    | 8bd37a47b23786027f6bea2334f9c674 | p08011101.dat |
| 01/17/08 | 17:55:03 | 7601477   | 684994b58535e85206b162e0c1e9da80 | p08011700.dat |
| 01/18/08 | 11:29:35 | 153396    | f790e84db1b1309ff3a9080274b9f919 | p08011701.dat |
| 01/18/08 | 11:40:53 | 161549    | 07f4d46786e3286258cf1f9d7825771e | p08011702.dat |
| 01/24/08 | 15:16:25 | 19248377  | 9d17bc741ce2ef287b47df3240d93f74 | p08012400.dat |
| 01/28/08 | 10:30:44 | 115418    | 927d2560a9f7e9caf48eeb98204b75dd | p08012800.dat |
| 01/31/08 | 18:31:18 | 3531756   | 461bd927ae8932dcae1ab7d3289f47ca | p08013101.dat |
| 02/07/08 | 18:39:33 | 205154    | 0141ded5b33ae58f6ca2e6f3f9131eb2 | p08020700.dat |
| 02/21/08 | 11:27:19 | 11927933  | 961145867e9d7c308444fdbc6af2bbec | p08022100.dat |
| 02/29/08 | 11:48:47 | 1487214   | ada9aba460639e7d192fa59759d210c9 | p08022900.dat |
| 02/29/08 | 12:17:05 | 1772159   | 6c63005393b0122f7de4581c3fe1319e | p08022901.dat |
| 03/05/08 | 20:08:38 | 1246053   | 152d3fdd000f1cd153f90027bf31d7d6 | p08030500.dat |
| 03/13/08 | 20:47:16 | 2119920   | d26d502f5b9a7ad6f401ed902b696a43 | p08031300.dat |
| 03/26/08 | 19:39:30 | 3601077   | 45a2c64cacf0f81965a6bf539f9e8ea0 | p08032600.dat |
| 04/02/08 | 17:19:45 | 3692090   | bbbac741d8b14e521a4b9700ecfe48d8 | p08040500.dat |
| 04/11/08 | 20:00:07 | 4827587   | 22ec972cf69c0929fa49aa9827fa6d2e | p08041400.dat |
| 04/23/08 | 18:58:30 | 1822386   | be6a8c0764a03c170d68705e5b5e75e6 | p08042500.dat |
| 05/08/08 | 13:35:28 | 3867425   | 9f256b1813b449f27dad5645375a61ec | p08050800.dat |
| 05/16/08 | 19:33:25 | 2160974   | 259b7464498b5db301bb03d87349e982 | p08051600.dat |
| 05/22/08 | 16:03:58 | 3780354   | dbffa75f096f43feafc79e0b1d4a87dd | p08052200.dat |
| 05/29/08 | 15:37:27 | 11723725  | 2bf62f04040185836d7c1e60fa2c095d | p08053000.dat |
| 06/05/08 | 14:20:16 | 1355842   | 5e50243044e2cc32c535092de158fdc9 | p08060600.dat |
| 06/11/08 | 19:11:34 | 1357195   | cc932482d5f78123016078f904b473a8 | p08061100.dat |
| 06/19/08 | 18:39:50 | 8778857   | c89ef910a7c885f1e1b911daf0cec9d3 | p08061900.dat |
| 06/26/08 | 20:17:49 | 231544    | 17e2b0edbdcb51576759f04b05359454 | p08062700.dat |
| 07/04/08 | 09:51:46 | 2794171   | 2ea6cab8c22a28c1b05a7bf270ead475 | p08070400.dat |
| 07/11/08 | 09:20:31 | 1378855   | 1aa3c6387947581f7214cacac66804de | p08071100.dat |
| 07/18/08 | 08:09:34 | 73691     | 9e416494b14f8d21e0194f7d46b48fc6 | p08071800.dat |
| 07/24/08 | 21:28:12 | 612127    | 98ac57893a42497a140805dfc2ca07c6 | p08072400.dat |
| 07/31/08 | 19:49:27 | 3477923   | 83a015689e01bbdfdbd956013e85396c | p08073100.dat |
| 08/12/08 | 17:52:25 | 2499488   | 43ec00a7a067662742fc252710eb24c7 | p08081800.dat |
| 08/28/08 | 13:02:12 | 7144180   | 1e019cea1dcc5359318e5b3b09dcb00c | p08082800.dat |
| 09/12/08 | 10:02:30 | 9977184   | 2a67e08906ed5a3541a7606996c31a41 | p08091200.dat |
| 09/12/08 | 13:37:52 | 5766      | 4f5dc46b26876cfb46e9dc150d278a48 | p08091202.dat |
| 09/26/08 | 09:46:27 | 11071972  | e062aebc20c5f7a27d2c4cef33a4b014 | p08092600.dat |
| 10/02/08 | 16:28:57 | 2698995   | f7eb0df25d469c713029c303e1cf3653 | p08100200.dat |
| 10/15/08 | 17:22:17 | 15758534  | 856de122839cdafe714b5ec00f212a4b | p08101700.dat |
| 01/05/09 | 11:21:10 | 390       | 8241094ef55689f1cb29da0f64ea13b0 | p09010500.dat |
| 01/13/09 | 15:37:01 | 5994      | a8faebcd719299693c7cba1ac02fd03a | p09011300.dat |
| 02/05/09 | 10:56:24 | 1236451   | 39d9055701aa7e68c6ef7327f19a9843 | p09020500.dat |
| 02/13/09 | 10:29:58 | 626548    | e6c5c29f48214ce6b855c8b447593dcd | p09021300.dat |
| 03/16/09 | 13:15:41 | 1574661   | debcf2ab086c25f45a20bdf4096ab41b | p09031600.dat |
| 05/14/09 | 12:53:03 | 6074      | d02e589c49287c975a6f5b086ce129ac | p09051500.dat |
| 07/29/09 | 10:25:16 | 300940    | 1382be0e4b9c337132bd4f75169dd8f7 | p09072900.dat |
| 09/08/09 | 10:37:43 | 6130      | 569770d78125c0799228452d25d3bf5d | p09091100.dat |
| 12/18/09 | 14:08:30 | 6156      | c84b2278dc97620bc21ac631f7cd201c | p09121800.dat |
| 12/18/09 | 14:11:11 | 1615      | 7d716d2bfe14dbcb092280439d762f07 | merge.txt     |
| 12/18/09 | 17:11:58 | 10268672  | 825d7422d463184780604ba20b01b258 | yo2.bin       |

### List of incremental updates (YGO3)
> I could recover a log (up until 2011-01) from a copy that someone used back in the days. All incremental updates are always getting applied over base files in YGO3 at runtime. So those files are probably forever lost?
1. p09122900.ypt
1. p10011500.ypt
1. p10012100.ypt
1. p10020300.ypt
1. p10021600.ypt
1. p10021700.ypt
1. p10030500.ypt
1. p10031100.ypt
1. p10032300.ypt
1. p10040200.ypt
1. p10041600.ypt
1. p10041601.ypt
1. p10042301.ypt
1. p10042302.ypt
1. p10042800.ypt
1. p10042801.ypt
1. p10051200.ypt
1. p10051901.ypt
1. p10052701.ypt
1. p10061100.ypt
1. p10061101.ypt
1. p10062101.ypt
1. p10062102.ypt
1. p10062400.ypt
1. p10070800.ypt
1. p10071500.ypt
1. p10072901.ypt
1. p10080300.ypt
1. p10080500.ypt
1. p10080600.ypt
1. p10081000.ypt
1. p10082600.ypt
1. p10090300.ypt
1. p10090302.ypt
1. p10090900.ypt
1. p10092900.ypt
1. p10101500.ypt
1. p10110100.ypt
1. p10111600.ypt
1. p10111900.ypt
1. p10112500.ypt
1. p10113000.ypt
1. p10120300.ypt
1. p10120303.ypt
1. p10120300.ypt
1. p10121600.ypt
1. p10121601.ypt
1. p10122400.ypt
1. p11010400.ypt
1. p11010700.ypt
1. p11011300.ypt

***
