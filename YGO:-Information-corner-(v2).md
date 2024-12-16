# Assets & Updates
[The page moved over to lostmedia Wiki for better visibility.](https://lostmediawiki.com/Yu-Gi-Oh_Online_(partially_found_defunct_online_game;_2004-2012))

# API duel logs
At one time (late 2009) the [game server API duel endpoint](https://web.archive.org/web/20091116092940/http://download.yugioh-online.net/duellogs/last/World/8/A/list.txt) was indexed by an search engine, that is related to duel replay data (world 8/A, "global world") and those were captured by archive.org. One log contains 500 matches at moment of capture. The duel logs are sadly incomplete, and the binary blobs in those contain only Card IDs (for the card search dialog in duel logs tab).

<a href="[url](https://github.com/derplayer/YuGiOh-PoC-ModTools/assets/18738917/e6174f18-ae74-4fda-a639-679a08806272)"><img src="https://github.com/derplayer/YuGiOh-PoC-ModTools/assets/18738917/e6174f18-ae74-4fda-a639-679a08806272" align="center" height="400" width="500" ></a>

[20091116092940_list.txt](https://github.com/derplayer/YuGiOh-PoC-ModTools/files/11939684/20091116092940_list.txt)

[20091217092639_list.txt](https://github.com/derplayer/YuGiOh-PoC-ModTools/files/11939686/20091217092639_list.txt)

# Duel logs (archived by players)
[duellogs_cyberponix.zip (2007-08)](https://github.com/user-attachments/files/16982027/duellogs_cyberponix.zip)

[duellogs_dubina.zip (2008-2009)](https://github.com/user-attachments/files/16982010/duellogs_dubina.zip)

# YGO2 Decks
Recovered decks from YGO2 clients.
[YGO2 Decks.zip](https://github.com/derplayer/YuGiOh-PoC-ModTools/files/12042995/YGO2.Decks.zip)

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
* not all operations have a string left)
| Case ID | Nullsub String | Parameters |
|---------|----------------|------------|
| 1       | "DUEL_VIEW_DUEL_START\n" | None |
| 2       | "DUEL_VIEW_DUEL_END iResult=%d\n" | iResult=%d |
| 3       | None | None |
| 4       | "DUEL_VIEW_PHASE_CHANGE iPlayer=%d iPhase=%d\n" | iPlayer=%d iPhase=%d |
| 5       | "DUEL_VIEW_TURN_CHANGE iPlayer=%d\n" | iPlayer=%d |
| 6       | "DUEL_VIEW_FIELD_CHANGE iPlayer=%d\n" | iPlayer=%d |
| 7       | "DUEL_VIEW_RUN_LIST iPlayer=%d iPos=%d iIndex=%d\n" | iPlayer=%d iPos=%d iIndex=%d |
| 8       | "DUEL_VIEW_BGM_UPDATE\n" | None |
| 9       | "DUEL_VIEW_BATTLE_INIT iPlayer=%d\n" | iPlayer=%d |
| 10      | "DUEL_VIEW_BATTLE_END\n" | None |
| 11      | "DUEL_VIEW_BATTLE_ATTACK iBtlSrc=%d iDefPlayer=%d iBtlDst=%d\n" | iBtlSrc=%d iDefPlayer=%d iBtlDst=%d |
| 12      | "DUEL_VIEW_BATTLE_RUN damage1P=%d damage2P=%d flag1P=%d flag2P=%d\n" | damage1P=%d damage2P=%d flag1P=%d flag2P=%d |
| 13      | "DUEL_VIEW_LIFE_SET iPlayer=%d iLife=%d\n" | iPlayer=%d iLife=%d |
| 14      | "DUEL_VIEW_LIFE_DAMAGE iPlayer=%d iDamage=%d fWait=%d iType=%d\n" | iPlayer=%d iDamage=%d fWait=%d iType=%d |
| 15      | "DUEL_VIEW_LIFE_RECOVER\n" | None |
| 16      | "DUEL_VIEW_HAND_SHUFFLE iPlayer=%d\n" | iPlayer=%d |
| 17      | "DUEL_VIEW_HAND_SHOW iPlayer=%d iIndex=%d wUniqueID=%d\n" | iPlayer=%d iIndex=%d wUniqueID=%d |
| 19      | "DUEL_VIEW_FIELD_CHANGE iPlayer=%d\n" | iPlayer=%d |
| 20      | "DUEL_VIEW_DECK_RESET iPlayer=%d iLocate=%d iPlayer=%d wUniqueID=%d\n" | iPlayer=%d iLocate=%d iPlayer=%d wUniqueID=%d |
| 21      | "DUEL_VIEW_DECK_FLIPTOP iPlayer=%d iLocate=%d\n" | iPlayer=%d iLocate=%d |
| 22      | "DUEL_VIEW_GRAVE_TOP iPlayer=%d iLocate=%d wCardID=%d\n" | iPlayer=%d iLocate=%d wCardID=%d |
| 23      | "DUEL_VIEW_CARD_LOCKON iPlayer=%d iLocate=%d iIndex=%d\n" | iPlayer=%d iLocate=%d iIndex=%d |
| 24      | "DUEL_VIEW_CARD_MOVE wEffect=%d wCardID=%d stFrom=%d stTo=%d\n" | wEffect=%d wCardID=%d stFrom=%d stTo=%d |
| 25      | "DUEL_VIEW_CARD_SWAP stFrom=%d stTo=%d\n" | stFrom=%d stTo=%d |
| 26      | None | None |
| 27      | None | None |
| 28      | "DUEL_VIEW_CARD_SET iPlayer=%d iLocate=%d fTurn=%d\n" | iPlayer=%d iLocate=%d fTurn=%d |
| 29      | "DUEL_VIEW_CARD_BREAK iPlayer=%d iPos=%d iIndex=%d wCardID=%d\n" | iPlayer=%d iPos=%d iIndex=%d wCardID=%d |
| 30      | "DUEL_VIEW_CARD_EXPLOSION iPlayer=%d iLocate=%d wCardID=%d\n" | iPlayer=%d iLocate=%d wCardID=%d |
| 32      | "DUEL_VIEW_CARD_HAPPEN wInternalID=%d\n" | wInternalID=%d |
| 33      | None | None |
| 34      | None | None |
| 35      | None | None |
| 37      | None | None |
| 38      | None | None |
| 39      | "DUEL_VIEW_MONST_SHUFFLE iPlayer=%d wFlag=%d\n" | iPlayer=%d wFlag=%d |
| 40      | None | None |
| 41      | None | None |
| 42      | None | None |
| 43      | None | None |
| 45      | None | None |
| 46      | "DUEL_VIEW_CHAIN_SET iPlayer=%d iSrcLocate=%d iNum=%d\n" | iPlayer=%d iSrcLocate=%d iNum=%d |
| 47      | "DUEL_VIEW_CHAIN_RUN iPlayer=%d iSrcLocate=%d iNum=%d\n" | iPlayer=%d iSrcLocate=%d iNum=%d |
| 49      | "DUEL_VIEW_RUN_DIALOG s_sStr=%s iType=%d iParam=%d\n" | s_sStr=%s iType=%d iParam=%d |
| 50      | "DUEL_VIEW_RUN_LIST iPlayer=%d iType=%d\n" | iPlayer=%d iType=%d |
| 51      | "DUEL_VIEW_RUN_SUMMON iPlayer=%d iLocate=%d wInternalCardID=%d\n" | iPlayer=%d iLocate=%d wInternalCardID=%d |
| 52      | "DUEL_VIEW_RUN_SUMMON CCardStatus=%d wInternalCardID=%d\n" | CCardStatus=%d wInternalCardID=%d |
| 53      | "DUEL_VIEW_RUN_FUSION iPlayer=%d wCardID=%d iNum=%d\n" | iPlayer=%d wCardID=%d iNum=%d |
| 54      | "DUEL_VIEW_RUN_DETAIL wInternalID=%d\n" | wInternalID=%d |
| 55      | "DUEL_VIEW_DECK_FLIPTOP iPlayer=%d iLocate=%d iNum=%d iFlash=%d iFace=%d\n" | iPlayer=%d iLocate=%d iNum=%d iFlash=%d iFace=%d |
| 56      | "DUEL_VIEW_RUN_DICE iPlayer=%d iLocate=%d iDice=%d\n" | iPlayer=%d iLocate=%d iDice=%d |
| 58      | "DUEL_VIEW_RUN_FINISH\n" | None |
| 59      | "DUEL_VIEW_RUN_EXODIA\n" | None |
| 60      | "DUEL_VIEW_RUN_VIJA iPlayer=%d iLocate=%d iIndex=%d fFinish=%d\n" | iPlayer=%d iLocate=%d iIndex=%d fFinish=%d |
| 62      | "DUEL_VIEW_RUN_EXTRA\n" | None |
