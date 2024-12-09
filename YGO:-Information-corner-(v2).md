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
