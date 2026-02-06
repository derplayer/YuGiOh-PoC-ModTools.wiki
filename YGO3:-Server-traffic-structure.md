Total different to previous YGO1/2 ones. They share nothing in common. Uses a (custom?) lib for simple binary tcp recv/send named "easyMultiPlay".

# Server packages
Someone captured a few decrypted packages before they closed the server back then.

[packets.txt](https://github.com/derplayer/YuGiOh-PoC-ModTools/files/11941826/packets.txt)
[plogin.txt](https://github.com/derplayer/YuGiOh-PoC-ModTools/files/11941827/plogin.txt)
[packets1.txt](https://github.com/derplayer/YuGiOh-PoC-ModTools/files/11941828/packets1.txt)

Archived from [here](https://www.elitepvpers.com/forum/private-server/2655667-release-yo-gi-oh-online-3-cryptography.html)
They are using "Blowfish" in order to Encrypt/Decrypt their buffer.
here is the Blowfish code in C# , you would need "libeay32.dll"

[Blowfish.cs](https://github.com/derplayer/YuGiOh-PoC-ModTools/files/11941837/Blowfish.txt)

they are using "NetworkToHostOrder" to wirte/read their packets , you can use it or convert it to "HostToNetworkOrder" , if you are going to convert them as I did, here what you wanna do on Sending/Receiving:-

onSending():
```
public override void Send(byte[] buffer) {
	byte[] temp = new byte[buffer.Length + 4];
	int length = IPAddress.NetworkToHostOrder(buffer.Length);
	length ^= 0x77777777; // encrypt/decrypt length of the packet!
	Array.Copy(BitConverter.GetBytes(length), temp, 4);
	Array.Copy(buffer, 0, temp, 4, buffer.Length);
	bf.Encrypt(temp, 4, buffer.Length);
	base.Send(temp);
}
```
onReceiving():
```
protected override void OnReceived(byte[] buffer) {   
	//get the correct length , TODO make a queue
	int len = IPAddress.HostToNetworkOrder(BitConverter.ToInt32(buffer, 0)) ^ 0x77777777;

	//you have to covert what ever you will read to NetworkToHostOrder, to be able to understand the packets!
	gameHandler.Handle(buffer,len);
}
```