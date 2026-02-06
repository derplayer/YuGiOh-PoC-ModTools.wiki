## Information corner for Yu-Gi-Oh Online 2: Duel Evolution (aka YGOV2)

# Assets & Updates
[Builds data](https://lostmediawiki.com/Yu-Gi-Oh_Online_(partially_found_defunct_online_game;_2004-2012))

[Content data](https://github.com/derplayer/YuGiOh-DuelEvolution-OfflineMod/wiki/YGO:-Official-changelog-(v2))

# Profile/Duellogs data (archived by players)
[duellogs_cyberponix.zip (2007-08)](https://github.com/user-attachments/files/16982027/duellogs_cyberponix.zip) - three profiles with some duellogs

[duellogs_dubina.zip (2008-2009)](https://github.com/user-attachments/files/16982010/duellogs_dubina.zip) - duellogs only

# YGO2 Decks
Recovered decks from YGO2 clients.
[YGO2 Decks.zip](https://github.com/derplayer/YuGiOh-PoC-ModTools/files/12042995/YGO2.Decks.zip)

# NPC Data
NPC data was streamed from server to client at runtime to the client (BIN format, decks, rewards and so on, not GFX), so those are basically lost forever. But they can be recreated more or less because many pages wrote down how the NPCs were structured.
* [DuelEvolution blog - Domino City 2008-02-10](https://duelevolution.wordpress.com/2007/09/09/npc-domino-city/)
* [DuelEvolution blog - 02/2009](https://web.archive.org/web/20090217110225/http://www.duelevolution.info/npc/)
* [DuelCity - October 4, 2007](https://web.archive.org/web/20071011032109/http://www.duelcity.com/index.php?categoryid=1&p2000_articleid=39)
* [DuelCity - October 19, 2007](https://web.archive.org/web/20071027055911/http://www.duelcity.com/index.php?categoryid=1&p2000_articleid=39)
* [DuelCity -  February 1, 2008](https://web.archive.org/web/20080410102542/http://www.duelcity.com/index.php?categoryid=1&p2000_articleid=39)
* [Yugipedia - Deck DATA](https://yugipedia.com/wiki/Yami_Yugi_(Online))

# CardPack data
All related files to it are under the path "data\cardpack". Booster packs are in .iid format. Structure Decks in .ydc format.
The relationship/definition format to match those files with Game IDs changed somewhere mid. 2007 onwards. In the game versions before, it worked with simple txt files. After the refactoring, it all moved into an "BIN" system that works similar to the card BIN system. The old files are still there but are from now on unused and out-of-date leftovers.
Data be verified at [YGO2 pack index.](https://web.archive.org/web/20081227150254fw_/http://www.geocities.jp/yugiohonlinepart000001/pkl.html)
or [here (Menu).](https://web.archive.org/web/20081231041745fw_/http://www.geocities.jp/yugiohonlinepart000001/menu.html)

# API duel logs
At one time (late 2009) the [game server API duel endpoint](https://web.archive.org/web/20091116092940/http://download.yugioh-online.net/duellogs/last/World/8/A/list.txt) was indexed by an search engine, that is related to duel replay data (world 8/A, "global world") and those were captured by archive.org. One log contains 500 matches at moment of capture. The duel logs are sadly incomplete, and the binary blobs in those contain only Card IDs (for the card search dialog in duel logs tab).

<a href="[url](https://github.com/derplayer/YuGiOh-PoC-ModTools/assets/18738917/e6174f18-ae74-4fda-a639-679a08806272)"><img src="https://github.com/derplayer/YuGiOh-PoC-ModTools/assets/18738917/e6174f18-ae74-4fda-a639-679a08806272" align="center" height="400" width="500" ></a>

[20091116092940_list.txt](https://github.com/derplayer/YuGiOh-PoC-ModTools/files/11939684/20091116092940_list.txt)

[20091217092639_list.txt](https://github.com/derplayer/YuGiOh-PoC-ModTools/files/11939686/20091217092639_list.txt)

# Hidden hotkeys (2006-10)
* In CPU debug duel: you can give yourself any card you want by pressing Ctrl + Click on any card, then inputting the card ID in the window popup.
* Hold Ctrl over any card to see its IDs under your LP. (debug label output)
* Pressing TAB on any card will make it blank.
* Press and hold 6 then press tab, this will shuffle your hand.
* Press and hold N then tab, will auto win. 
* Press and hold Q then tab, this will close the game (lol)
* Additional debug output (only visible via restored log stubs): SHIFT + W, SHIFT + E, SHIFT + X, SHIFT + C

# Card ID list (can be used in Ctrl+Click hotkey dialog)
[Card_IDs.txt](https://github.com/user-attachments/files/18048732/Card_IDs.txt)

# Buggy cards (2006-10)
* Cyber Jar
* Giant Germ
* Monster Reborn

# ASM notes (2006-10)
`0x003432F0` default deck address (HEX)
`0x7432F0` default deck address (BASE)
`0x7432A0` (addr deck start xref)

# Scene ID List (2006-10 (aka 2006-12) - names are thought up)
`Scene switch at: 0x00596340`
* 0: empty scene (default)
* 1: default (server patch check boot)
* 2: logo
* 3: menu
* 4: login
* 5: login-username
* 6: player_profile_creation
* 7: yo2ConnectLobbyScene (netLobby ERROR)
* 8: ChangeAvatar (not finished)
* 9: Map_scene? (broken, hangs at YG_MSG_REQAVATARINFO)
* 10: broken region text scene (unk)
* 11: main_ui_scene (hangs at YG_MSG_REQBLOCKPLAYERLIST)
* 12: yo2AreaMapScene (broken)
* 13: test debug menu
* 14: debug submenu
* 15: debug submenu
* 16: debug submenu (unlisted, return button at right)
* 17: MAP debug scene
* 18: lobby debug (crashes)
* 19: ui popup dialog (crashes)
* 20: duel_scene_card_ui_widget
* 21: crashes
* 22: debug submenu
* 23: empty scene
* 24: duel_stackdeck
* 25: crashes normally (but redirects at end of scene 24 (when match is done) to scene 13, debug menu)
* 26: duel_janken
* 27: debug submenu
* 28: yo2CardSwapDummyScene (crashes)
* 29: debug submenu
* 30: duel_best_of_3
* 31: debug submenu (deck submenu)
* 32: deck editor
* 33: debug submenu (deck submenu - kaban SAVE)
* 34: debug submenu (deck submenu - trade menu)
* 35: debug submenu (return dialog)
* 36: debug submenu (avatar edit prototype)

# Scene ID List (2008-11, names are thought up)
* 1: login_boot_scene
* 2: konami_splashscreen_scene
* 3: korea_rating_splashscreen
* 4: main_menu_scene
* 5: login_info_box_scene
* 6: login_userpass_scene
* 7: create_player_profile_scene
* 8: connect_to_lobby_scene
* 9: create_avatar_scene
* 10: player_room_scene
* 11: unk_scene_lobby_ingame_related
* 12: main_ingame_lobby_scene
* 13: tournament_scene
* 14: shop_scene
* 15: debug_menu_scene
* 16: UNKNOWN
* 17: user_pass_dialog_scene
* 18: empty_debug_scene
* 19: UNKNOWN (stress test?)
* 20: map_viewer_debug_scene
* 21: debug_npc_dialog_scene
* 22: UNKNOWN (result screen related?)
* 23: UNKNOWN (redirects to tournament scene)
* 24: won_card_scene
* 25: UNKNOWN
* 26: debug_card_type_scene
* 28: replay_duel_scene;
* 29: duel_log_download_scene/duel_end_scene
* 30: replay_duel_janken_scene
* 31: UNKNOWN
* 32: duel_log_download_scene_alternative
* 33: duellog_upload_test_http
* 34: START_DUEL (Mode 1)
* 35: UNKNOWN
* 36: deck_editor_scene
* 37: deck_edit_oponent_wait

![2024-09-16_03-15-07](https://github.com/user-attachments/assets/f7088cdd-6d72-4659-99b4-dc33087aabbc)
* 38: card_trade_dialog_scene
* 39: player_bin_related_scene
* 40: tournament_price_scene
* 41: colorgrade_debug_scene
* 42: avatar_create_debug_scene

# Card board operation IDs (2007-03)
* not all operations have a string left

| Case ID | Nullsub String | Parameters |
|---------|----------------|------------|
| 1       | "DUEL_VIEW_DUEL_START\n" | None |
| 2       | "DUEL_VIEW_DUEL_END" | iResult=%d |
| 3       | None | None |
| 4       | "DUEL_VIEW_PHASE_CHANGE\n" | iPlayer=%d iPhase=%d |
| 5       | "DUEL_VIEW_TURN_CHANGE\n" | iPlayer=%d |
| 6       | "DUEL_VIEW_FIELD_CHANGE\n" | iPlayer=%d |
| 7       | "DUEL_VIEW_RUN_LIST\n" | iPlayer=%d iPos=%d iIndex=%d |
| 8       | "DUEL_VIEW_BGM_UPDATE\n" | None |
| 9       | "DUEL_VIEW_BATTLE_INIT\n" | iPlayer=%d |
| 10      | "DUEL_VIEW_BATTLE_END\n" | None |
| 11      | "DUEL_VIEW_BATTLE_ATTACK\n" | iBtlSrc=%d iDefPlayer=%d iBtlDst=%d |
| 12      | "DUEL_VIEW_BATTLE_RUN\n" | damage1P=%d damage2P=%d flag1P=%d flag2P=%d |
| 13      | "DUEL_VIEW_LIFE_SET\n" | iPlayer=%d iLife=%d |
| 14      | "DUEL_VIEW_LIFE_DAMAGE\n" | iPlayer=%d iDamage=%d fWait=%d iType=%d |
| 15      | "DUEL_VIEW_LIFE_RECOVER\n" | None |
| 16      | "DUEL_VIEW_HAND_SHUFFLE\n" | iPlayer=%d |
| 17      | "DUEL_VIEW_HAND_SHOW\n" | iPlayer=%d iIndex=%d wUniqueID=%d |
| 19      | "DUEL_VIEW_FIELD_CHANGE\n" | iPlayer=%d |
| 20      | "DUEL_VIEW_DECK_RESET\n" | iPlayer=%d iLocate=%d iPlayer=%d wUniqueID=%d |
| 21      | "DUEL_VIEW_DECK_FLIPTOP\n" | iPlayer=%d iLocate=%d |
| 22      | "DUEL_VIEW_GRAVE_TOP\n" | iPlayer=%d iLocate=%d wCardID=%d |
| 23      | "DUEL_VIEW_CARD_LOCKON\n" | iPlayer=%d iLocate=%d iIndex=%d |
| 24      | "DUEL_VIEW_CARD_MOVE\n" | wEffect=%d wCardID=%d stFrom=%d stTo=%d |
| 25      | "DUEL_VIEW_CARD_SWAP\n" | stFrom=%d stTo=%d |
| 26      | None | None |
| 27      | None | None |
| 28      | "DUEL_VIEW_CARD_SET\n" | iPlayer=%d iLocate=%d fTurn=%d |
| 29      | "DUEL_VIEW_CARD_BREAK\n" | iPlayer=%d iPos=%d iIndex=%d wCardID=%d |
| 30      | "DUEL_VIEW_CARD_EXPLOSION\n" | iPlayer=%d iLocate=%d wCardID=%d |
| 32      | "DUEL_VIEW_CARD_HAPPEN\n" | wInternalID=%d |
| 33      | None | None |
| 34      | None | None |
| 35      | None | None |
| 37      | None | None |
| 38      | None | None |
| 39      | "DUEL_VIEW_MONST_SHUFFLE\n" | iPlayer=%d wFlag=%d |
| 40      | None | None |
| 41      | None | None |
| 42      | None | None |
| 43      | None | None |
| 45      | None | None |
| 46      | "DUEL_VIEW_CHAIN_SET\n" | iPlayer=%d iSrcLocate=%d iNum=%d |
| 47      | "DUEL_VIEW_CHAIN_RUN\n" | iPlayer=%d iSrcLocate=%d iNum=%d |
| 49      | "DUEL_VIEW_RUN_DIALOG\n" | s_sStr=%s iType=%d iParam=%d |
| 50      | "DUEL_VIEW_RUN_LIST\n" | iPlayer=%d iType=%d |
| 51      | "DUEL_VIEW_RUN_SUMMON\n" | iPlayer=%d iLocate=%d wInternalCardID=%d |
| 52      | "DUEL_VIEW_RUN_SUMMON\n" | CCardStatus=%d wInternalCardID=%d |
| 53      | "DUEL_VIEW_RUN_FUSION\n" | iPlayer=%d wCardID=%d iNum=%d |
| 54      | "DUEL_VIEW_RUN_DETAIL\n" | wInternalID=%d |
| 55      | "DUEL_VIEW_DECK_FLIPTOP\n" | iPlayer=%d iLocate=%d iNum=%d iFlash=%d iFace=%d |
| 56      | "DUEL_VIEW_RUN_DICE\n" | iPlayer=%d iLocate=%d iDice=%d |
| 58      | "DUEL_VIEW_RUN_FINISH\n" | None |
| 59      | "DUEL_VIEW_RUN_EXODIA\n" | None |
| 60      | "DUEL_VIEW_RUN_VIJA\n" | iPlayer=%d iLocate=%d iIndex=%d fFinish=%d |
| 62      | "DUEL_VIEW_RUN_EXTRA\n" | None |
