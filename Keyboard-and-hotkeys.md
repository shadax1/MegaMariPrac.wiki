When the game is focused, it "reserves" the keyboard for itself by binding every key internally to a static memory address of `1 byte` per key. As a result, when using another application's hotkey while the game is focused, nothing will happen. For instance, `Shift+Win+S` is a hotkey combination that lets you capture a region on Windows; however, while the game is focused, this shortcut won't do anything.

This concept leads to the inability to create hotkeys for the practice tool the "traditional way", leaving us with only 1 solution: fighting fire with fire aka using the game's static addresses of each key to do an action upon being pressed.

As explained, one key will have a dedicated static memory address of `1 byte`. That byte will be at `0` when the key isn't pressed and `128` when pressed.

## Keys and addresses
Assuming we use the base static address `megamari.exe+E3400`, we can add one of the following offsets to find "modifier keys", which are used for hotkey combinations:
| Modifier key | Address |
|:---:|:---:|
|LShift|`0xB2`|
|RShift|`0xBE`|
|LControl|`0xA5`|
|RControl|`0x125`|
|LAlt|`0xC0`|
|RAlt|`0x140`|

The following offsets are for "regular keys":
| Key | Address |
|:---:|:---:|
|1|`0x8A`|
|2|`0x8B`|
|3|`0x8C`|
|4|`0x8D`|
|5|`0x8E`|
|6|`0x8F`|
|7|`0x90`|
|8|`0x91`|
|9|`0x92`|
|0|`0x93`|
|A|`0xA6`|
|B|`0xB8`|
|C|`0xB6`|
|D|`0xA8`|
|E|`0x9A`|
|F|`0xA9`|
|G|`0xAA`|
|H|`0xAB`|
|I|`0x9F`|
|J|`0xAC`|
|K|`0xAD`|
|L|`0xAE`|
|M|`0xBA`|
|N|`0xB9`|
|O|`0xA0`|
|P|`0xA1`|
|Q|`0x98`|
|R|`0x9B`|
|S|`0xA7`|
|T|`0x9C`|
|U|`0x9E`|
|V|`0xB7`|
|W|`0x99`|
|X|`0xB5`|
|Y|`0x9D`|
|Z|`0xB4`|
|NumPad0|`0xDA`|
|NumPad1|`0xD7`|
|NumPad2|`0xD8`|
|NumPad3|`0xD9`|
|NumPad4|`0xD3`|
|NumPad5|`0xD4`|
|NumPad6|`0xD5`|
|NumPad7|`0xCF`|
|NumPad8|`0xD0`|
|NumPad9|`0xD1`|
|Multiply|`0xBF`|
|Add|`0xD6`|
|Subtract|`0xD2`|
|Decimal|`0xDB`|
|Divide|`0x13D`|