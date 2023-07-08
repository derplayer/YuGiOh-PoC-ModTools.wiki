Potential info for server emu? Those messages would be need to be implemented for working server emu.
It's very nice, that every server related call has a debug output message.

Also: The Yu-Gi-Oh 2 Online 2006 ver. was build with all debug stuff intact. (but server pipeline is bigger.)
The Yu-Gi-Oh 2 Online 2008 ver. has gigantic RTTI signature leaks, but also the most API calls.

# Server endpoint:
> Compiled with: Visual C (.NET 2002) or Visual C (.NET 2003)

> * Server endpoint: "yugi-gate01.yugioh-online.net"
> * Server port: "5730"

> * Server endpoint (YGO2 2008-01 version only): "yugi-gate02.yugioh-online.net"
> * Server port: "5730"

## Traffic flow for 2004-09 build (with domain redirect, without it will wait for a server answer forever until timeout kicks in (minutes))
### Used tool: IDA Free 8.3
> * prepare socket for endpoint (005DB2EC)
> * try to connect to namespace via wsocket32 (005DB310)
> * domain does not exist anymore, addres cant be resolved (duh)
> * set succesfull_connection flag to -1 (at success it would be 2, set at 005DB32B)
> * return error code -812

> * when success = 2 (hosts.txt - yugi-gate01.yugioh-online.net 127.0.0.1)
> * use wsocet32 send/recv
> * prepare a 0x18 (24) long message request
> * send it (at 005DA9B6)
> * Content: "7A A0 5A 55 5A A5 5A 54 9A 87 E2 B0 41 7C CD 96 E0 53 FF D2 E0 9C 07 DA"
> * recv parse secret key (005DA500)(from our tcp fake server) 
> * validate length (not 0x00, not bigger than 0x24)(005DA56C)
> * validate secret key ("ZUABCD") (modulo 4 & ^=)?
> * auth failed (005DA6F0) return error code -50

## TCP OUT

// SPECIAL
> * request \'YG_MSG_GETTRUNK\' sent

***

> * request \'YG_MSG_REQCCODE\' sent.\n
> * request \'YG_MSG_PSELECT\' sent.\n
> * request \'YG_MSG_REQBLOCKLIST\' sent.\n
> * request \'YG_MSG_ENTERBLOCK\' sent.\n
> * request \'YG_MSG_REQBLOCKPLAYERLIST\' sent.\n
> * request \'YG_MSG_REQDUELROOMLIST\' sent.\n
> * request \'YG_MSG_REQCREATEROOM\' sent.\n
> * request \'YG_MSG_REQDELETEROOM\' sent.\n
> * request \'YG_MSG_REQMATCH\' sent.\n
> * request \'YG_MSG_MATCHOFFERREPLY\' sent.\n
> * request \'YG_MSG_CANCELREQMATCH\' sent.\n
> * request \'YG_MSG_CHAT\' sent.\n
> * request \'YG_MSG_REQWATCH\' sent.\n
> * request \'YG_MSG_REQCHATROOMLIST\' sent.\n
> * request \'YG_MSG_REQCREATECHATROOM\' sent.\n
> * request \'YG_MSG_REQENTERCHATROOM\' sent.\n
> * request \'YG_MSG_REQCHATMEMBERLIST\' sent.\n
> * request \'YG_MSG_REQEXITCHATROOM\' sent.\n
> * request \'YG_MSG_SELECTCARDPACK\' sent.\n
> * request \'YG_MSG_RESETAUTOWAIT\' sent.\n
> * request \'YG_MSG_SENDMAIL\' sent.\n

## TCP IN

// SPECIAL
> * get msg:YG_MSG_TRUNKDATASTART
> * get msg:YG_MSG_TRUNKDATA
> * get msg:YG_MSG_TRUNKDATAEND
> * get msg:YG_MSG_DELPLAYERRESULT
> * get msg:YG_MSG_PLAYERLIST
> * get msg:YG_MSG_REGPLAYERRESULT
> * get msg:YG_MSG_AUTHRESULT
> * get msg:YG_MSG_CHALLENGE

***

> * get msg:YG_MSG_CARDPACKLISTNOTICE\n
> * get msg:YG_MSG_SELECTCARDPACKRESULT\n
> * get msg:YG_MSG_GETMAILCOUNTRESULT\n
> * get msg:YG_MSG_RCVMAILLISTDATA\n
> * get msg:YG_MSG_RCVMAILLISTEND\n
> * get msg:YG_MSG_RCVMAILLISTSTART\n
> * get msg:YG_MSG_SHORTMAILNOTICE\n
> * get msg:YG_MSG_SENDMAILRESULT\n
> * get msg:YG_MSG_REQFRIENDSEARCHRESULT\n
> * get msg:YG_MSG_FRIENDNOTICE\n
> * get msg:YG_MSG_FRIENDOFFER\n
> * get msg:YG_MSG_REQFRIENDRESULT\n
> * get msg:YG_MSG_GETPIDBYPNAMERESULT\n
> * get msg:YG_MSG_EXITCHATROOMRESULT\n
> * get msg:YG_MSG_CHATMEMBERLISTEND\n
> * get msg:YG_MSG_ENTERCHATROOM\n
> * get msg:YG_MSG_CREATECHATROOMRESULT\n
> * get msg:YG_MSG_CHATMEMBERLIST\n
> * get msg:YG_MSG_CHATMEMBERLISTSTART\n
> * get msg:YG_MSG_CHATROOMLISTEND\n
> * get msg:YG_MSG_CHATROOMLIST\n
> * get msg:YG_MSG_CHATROOMLISTSTART\n
> * get msg:YG_MSG_CHATNOTICE\n
> * get msg:YG_MSG_AUTODUELSTART\n
> * get msg:YG_MSG_RESETAUTOWAITRESULT\n
> * get msg:YG_MSG_REQWATCHRESULT\n
> * get msg:YG_MSG_DUELSERVERNOTICE\n
> * get msg:YG_MSG_DUELABORT\n
> * get msg:YG_MSG_CANCELREQMATCHRESULT\n
> * get msg:YG_MSG_CANCELREQMATCH\n
> * get msg:YG_MSG_OFFERTIMEOUT\n
> * get msg:YG_MSG_MATCHOFFER\n
> * get msg:YG_MSG_REQMATCHRESULT\n
> * get msg:YG_MSG_DELETEROOMRESULT\n
> * get msg:YG_MSG_CREATEROOMRESULT\n
> * get msg:YG_MSG_DUELROOMLISTEND\n
> * get msg:YG_MSG_DUELROOMLIST\n
> * get msg:YG_MSG_DUELROOMLISTSTART\n
> * get msg:YG_MSG_BLOCKPLAYERLISTEND\n
> * get msg:YG_MSG_BLOCKPLAYERLISTDATA\n
> * get msg:YG_MSG_BLOCKPLAYERLISTSTART\n
> * get msg:YG_MSG_ENTERBLOCKRESULT\n
> * get msg:YG_MSG_PLAYERDATAUPDATE\n
> * get msg:YG_MSG_BLOCKLIST\n
> * get msg:YG_MSG_PSELECTRESULT\n