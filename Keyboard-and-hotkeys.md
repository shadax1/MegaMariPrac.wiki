When the game is focused, it "reserves" the keyboard for itself by binding every key internally to a static memory address of `1 byte` per key. As a result, when using another application's hotkey while the game is focused, nothing will happen. For instance, `Shift+Win+S` is a hotkey combination that lets you capture a region on Windows; however, while the game is focused, this shortcut won't do anything.

This concept leads to the inability to create hotkeys for the practice tool the "traditional way", leaving us with only 1 solution: fighting fire with fire aka using the game's static addresses of each key to do an action upon being pressed.

As explained, one key will have a dedicated static memory address of `1 byte`. That byte will be at `0` when the key isn't pressed and `128` when pressed.

## Keys and addresses
Below is a table of the static memory addresses for "modifier keys", which will allow hotkey combinations:
| Modifier key | Address |
|:---:|:---:|
|LShift|`0xE34B2`|
|RShift|`0xE34BE`|
|LControl|`0xE34A5`|
|RControl|`0xE3525`|
|LAlt|`0xE34C0`|
|RAlt|`0xE3540`|

Below is a table of the static memory addresses for "regular keys":
| Key | Address |
|:---:|:---:|
|1|`0xE348A`|
|2|`0xE348B`|
|3|`0xE348C`|
|4|`0xE348D`|
|5|`0xE348E`|
|6|`0xE348F`|
|7|`0xE3490`|
|8|`0xE3491`|
|9|`0xE3492`|
|0|`0xE3493`|
|A|`0xE34A6`|
|B|`0xE34B8`|
|C|`0xE34B6`|
|D|`0xE34A8`|
|E|`0xE349A`|
|F|`0xE34A9`|
|G|`0xE34AA`|
|H|`0xE34AB`|
|I|`0xE349F`|
|J|`0xE34AC`|
|K|`0xE34AD`|
|L|`0xE34AE`|
|M|`0xE34BA`|
|N|`0xE34B9`|
|O|`0xE34A0`|
|P|`0xE34A1`|
|Q|`0xE3498`|
|R|`0xE349B`|
|S|`0xE34A7`|
|T|`0xE349C`|
|U|`0xE349E`|
|V|`0xE34B7`|
|W|`0xE3499`|
|X|`0xE34B5`|
|Y|`0xE349D`|
|Z|`0xE34B4`|
|NumPad0|`0xE34DA`|
|NumPad1|`0xE34D7`|
|NumPad2|`0xE34D8`|
|NumPad3|`0xE34D9`|
|NumPad4|`0xE34D3`|
|NumPad5|`0xE34D4`|
|NumPad6|`0xE34D5`|
|NumPad7|`0xE34CF`|
|NumPad8|`0xE34D0`|
|NumPad9|`0xE34D1`|
|Multiply|`0xE34BF`|
|Add|`0xE34D6`|
|Subtract|`0xE34D2`|
|Decimal|`0xE34DB`|
|Divide|`0xE353D`|