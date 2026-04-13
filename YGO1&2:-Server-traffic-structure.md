Potential info for server emu? Those messages would be need to be implemented for working server emu.
It's very nice, that every server related call has a debug output message.

Also: The Yu-Gi-Oh 2 Online 2006 ver. was build with all debug stuff intact. (but server pipeline is bigger.)
The Yu-Gi-Oh 2 Online 2008 ver. has gigantic RTTI signature leaks, but also the most API calls.

# GATE endpoint:
> YGO1
> * GATE endpoint: "yugi-gate01.yugioh-online.net"
> * GATE port: "5730"

> YGO2
> * GATE endpoint "yugi-gate02.yugioh-online.net"
> * GATE port: "5730"

<pre>
Default GATE address and port are set by system.dat. (encrypted). It is NOT hardcoded in the executable!
YGO1/2 come with a default system.dat configuration that points to "yugi-gate01" (master server?) or "yugi-gate02" (beta server?) set.
It contains way more property fields like "GATEPORT" for example.
The function of the gate is to foward the client to the real GAME server. The GATE server returns an IP and PORT message for it.
</pre>

## Traffic flow for 2004-09 build (with domain redirect, without it will wait for a server answer forever until timeout kicks in (minutes))
> Compiled with: Visual C (.NET 2002) or Visual C (.NET 2003)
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
> * validate secret key (0x5AA55A55) (modulo 4 & ^=)?
> * auth failed (005DA6F0) return error code -50