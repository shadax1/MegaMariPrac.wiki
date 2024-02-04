This memory space seems to be generally used for things related to stages, types of screen currently shown, character states, loading flags and such.

### STATE
*State in which the playable character currently is.*  
| Address | Length |
|:---:|:---:|
|`"megamari.exe"+0xDD6C0`|`1 byte`|

| Possible value | Description |
|:---:| --- |
|`0`|game is loading a stage or showing `状況開始` on screen|
|`1`|player can enter inputs|
|`2`|character is transitioning to the left|
|`4`|character is transitioning upwards|
|`5`|character is transitioning downwards|
|`14`|character is transitioning to the right|
|`6`|player won against a boss, a fanfare will be playing and the character won't teleport|
|`7`|player won against a boss, no fanfare will be playing and the character will teleport|
|`8`|player won against a boss, no fanfare will be playing and the character won't teleport|
|`9`|game is fully refilling the current character's hp|
|`10`|game is fully refilling the current weapon's ammo|
|`11`|game is showing the menu|
|`12`|game is going through a character death sequence|

### STAGE_ID
*Current stage ID.*  
| Address | Length |
|:---:|:---:|
|`"megamari.exe"+0xDD6C4`|`1 byte`|

| Possible value | Description |
|:---:| --- |
|`0`|Reimu's stage|
|`1`|Cirno's stage|
|`2`|Sakuya's stage|
|`3`|Remilia's stage|
|`4`|Youmu's stage|
|`5`|Yuyuko's stage|
|`6`|Reisen's stage|
|`7`|Eirin's stage|
|`8`|1st Patchouli stage|
|`9`|2nd Patchouli stage|
|`12`|3rd Patchouli stage|
|`13`|4th Patchouli stage|
|`10`|5th Patchouli stage|
|`11`|6th Patchouli stage|
|`15`|Credits (stage) screen|

### SCREEN_TYPE
*Type of screen the player is currently on.*  
| Address | Length |
|:---:|:---:|
|`"megamari.exe"+0xE3614`|`1 byte`|

| Possible value | Description |
|:---:| --- |
|`0`|game is showing the title screen|
|`1`|game is showing the stage select screen|
|`2`|game is showing a stage loading screen|
|`3`|game is showing a stage|
|`4`|game is showing the weapon get screen|
|`5`|game is showing a dedicated special weapon get screen|
|`6`|game is showing the game over screen|
|`7`|game is showing the patchouli castle screen|
|`8`|game is showing the continue or password screen|
|`9`|game is showing the key config screen|

### DELAY  
*Used between 2 events, usually to let a song fully play. For instance, when the player collects a boss' weapon (first event), the value of this address will go up until it reaches a specific value, then the playable character will teleport out of the stage (second event).*  
| Address | Length | Values |
|:---:|:---:|:---:|
|`"megamari.exe"+0xDD6D4`|`1 byte`|`0 ➜ 255`|

### SCREEN_TIMER  
*When entering a new screen, the value of this address will start from zero and increment by 1 per frame. It will go back to 0 during a screen transition and start incrementing again after said transition.*  
| Address | Length | Values |
|:---:|:---:|:---:|
|`"megamari.exe"+0xDD6D8`|`4 bytes`|`0 ➜ 4,294,967,295`|
