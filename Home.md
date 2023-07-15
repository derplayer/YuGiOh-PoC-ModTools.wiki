Welome on the Power of Chaos mod wiki.
This wiki contains information about the Yu-Gi-Oh: Power of Chaos and Yu-Gi-Oh: Online games.
This home page is mostly used by me as a note page for important information.

# Power of Chaos vs Online
The compile time of the "SHOUNEN JUMP Preview of Yu-Gi-Oh! Online" and "Yu-Gi-Oh! Power of Chaos - Joey the Passion" is just 1 month apart. They share the same codebase, but have disabled the CPU duel code/assets and reworked the LAN mode into full online infrastructure. Or the other way around (they ripped apart Yu-Gi-Oh! Online and hacked together a LAN IP mode). The "Yu-Gi-Oh! Online" executable still has references to files, that don't exist anymore, but still do in "Joey the Passion". It has also intact CPU AI code, but not referenced anymore and removed in 2005+ builds (and then re-added back in YGO2).

# Open source librarys used in the game
Power of Chaos v1 (Y/K/JTP) and v2 (Online) engine is in reality the public domain [yaneSDK engine](https://tetris.wiki/YaneuraoGameScript_2000) combined with a few smaller libs. (libjpeg, libpng, zlib, etc.)

The SDK version that was used in Y/K/JTP is probably from the SDKv2 branch.
The SDK version that was used in YGO is probably a SDKv2/SDKv3 hybrid version (for example, the audio system is from SDK v2, but the task system is from SDK v3).

This was proven by the RTTI information left in YGO2008 version and the similarity of code structures.

# Status
* Yu-Gi-Oh! Yugi/Kaiba/JTP is 100% supported.
* Yu-Gi-Oh! Online is 100% supported.
* Yu-Gi-Oh! Online: Duel Evolution is ~75% supported. (no support for flash files)
* Yu-Gi-Oh! Online: Duel Accelerator is not supported (yet?, they are about ~10% similar).

Yu-Gi-Oh! Online: Duel Evolution is a major engine upgrade, but the core codebase and networking is still the same.
It's the best version for reserve engineering, because it is full of debug stuff and feature rich. But barely any client installer survived.

Yu-Gi-Oh! Online: Duel Accelerator is far apart from the older entries. The engine was rewritten with the help of the opensource engine [Irrlicht Engine](https://irrlicht.sourceforge.io/). "easyMultiPlay" lib(?) is used for network communication.

[Check out the YGO archive for available freeware installer here!](https://archive.org/details/yu-gi-oh-online-archive)

Useful Power of Chaos Modding Resources
* [Kaiba Corporation Workstation with offline patch](https://archive.org/details/kaiba-corporation-workstation-yu-gi-oh-poc) (not implemented yet into ModTools)
* [Kaiba Corporation Workstation tutorial (Changing Card Attack, Defense, Type, Values and Stars)](https://www.youtube.com/watch?v=3VejnnqkFDs)
* [Power of Chaos modding tutorial series](https://www.youtube.com/playlist?list=PLFjKV3y-QNnW-YM5q28Waeok1PYb7z1qh)