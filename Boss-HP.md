For some reason, boss hp requires a different offset and quite a bit more fiddling to find consistently.

## Boss HP
| Address | Length | Values |
|:---:|:---:|:---:|
|`megamari.exe+CF708`|`2 bytes`|`0 ➜ 280`|

## Steps to find boss hp address
+ open cheat engine and attach it to the game
+ enter a boss fight and wait until the boss hp bar is fully filled
+ set `Scan Type` to `Exact Value` and `Value Type` to `2 bytes`
+ enter the value `280` and hit scan
+ attack the boss once
+ set `Scan Type` to `Decreased Value` and hit scan
+ attack the boss again then scan again
+ do so until you find a value that resembles boss hp and add the address to the list
+ right click on the address and select `Find out what writes to this address` -> a window with an empty table will show up
+ attack the boss again -> an entry should show up in the table, double click it
+ a small window will show with a line in the middle saying something like `The value of the pointer needed to find this address is probably XXXXXXXX`
+ note whatever value `XXXXXXXX` is for you
+ go back to cheat engine's main window and start a new scan
+ check the `Hex` checkbox and enter the `XXXXXXXX` address from earlier then hit scan
+ normally you should get a single green address in the results -> add it to the list
+ right click on the newly added address and select `Change Record` -> `Address`
+ check the `Pointer` checkbox and uncheck the `Hexadecimal` checkbox
+ hit `OK` and that's it!!
