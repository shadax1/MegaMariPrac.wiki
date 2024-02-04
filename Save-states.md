## Current implementation
Currently, the way save states are implemented in the practice tool is by writing the following values into the `C:\Users\Username\AppData\Roaming\MegaMariPrac\savestates.cfg` file based on the stage the player is in:
+ X
+ Y
+ Character
+ CharacterSprite
+ CharacterWeapon
+ MarisaHP
+ AliceHP
+ Lives
+ Tanks
+ MenuCursor
+ All weapon ammo
+ All weapon flags
+ Camera1X
+ Camera1Y
+ Camera2X
+ Camera2Y
+ CameraViewX
+ CameraViewY

## Shortcomings
Obviously, these are only a few select values that may make the loaded state feel different than the saved one. Most notably, enemy and projectile placements are completely ignored with this kind of save state.

## Memory dumping
As explained in [this section](https://github.com/shadax1/MegaMariPrac/wiki/Pointer-and-offsets#offsets), I use the base address `"megamari.exe"+DB0D4` to which I add offsets to reach certain values in memory. To my understanding, offsets going from `0x0` until `0xFFFF` are likely relevant in the context of elements present on screen, such as character & enemy related information as well as projectiles, etc...

This means you could technically dump 65535 bytes (`0xFFFF`) into a file and then try to read/write all those bytes from/into memory respectively for a proper save state system like on an emulator. Issue is that you would obviously end up with a 65MB file for a single save state which is:
+ a lot of disk space taken in the long run
+ going to be slow to write this many bytes in a quick manner so that elements on screen are where they were when the save state process was initiated
