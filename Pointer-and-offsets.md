## Offsets
The pointer scanning option in Cheat Engine helped me find the following offsets:
| |
|:---:|
|`0xCF6E4`|
|`0xDB0D4`|
|`0xDB0D8`|

Any of those 3 would do the work so I randomly went with `0xDB0D4`. This offset will then be added to the process name `"megamari.exe"`.  

From here, all we need to do is add an additional offset for our pointer to point to the desired address and then do reads & writes.  
*Example:* `"megamari.exe"+DB0D4+CC` will point to Marisa's HP value.  

The additional offsets that were relevant in making the practice tool are documented below.  
*Note: the offsets below will only work with `0xDB0D4` as the initial offset.*

## Additional offsets
### X & Y
*Coordinates of the character.*  
| Name | Offset | Length | Values |
|:---:|:---:|:---:|:---:|
|X|`0x70`|`4 bytes (float)`|`0 ➜ ????`|
|Y|`0x74`|`4 bytes (float)`|`0 ➜ ????`|

### CAMERA
*The following values all seem important when it comes to camera. I honestly don't fully understand them all so I went with best effort when it comes to naming.*  
| Name | Offset | Length |
|:---:|:---:|:---:|
|CAMERA_X_1|`0xF480`|`4 bytes (float)`|
|CAMERA_Y_1|`0xF484`|`4 bytes (float)`|
|CAMERA_X_2|`0xF488`|`4 bytes (float)`|
|CAMERA_Y_2|`0xF48C`|`4 bytes (float)`|
|CAMERA_VIEW_X|`0xF3B8`|`1 byte`|
|CAMERA_VIEW_Y|`0xF3BC`|`1 byte`|

### CHARACTER
*Currently selected character.*  
| Offset | Length |
|:---:|:---:|
|`0xC9`|`1 byte`|

| Possible value | Description |
|:---:| --- |
|`0`|the player is currently controlling Marisa|
|`1`|the player is currently controlling Alice|

### HP
*HP value of a character.*  
| Name | Offset | Length | Values |
|:---:|:---:|:---:|:---:|
|MARISA_HP|`0xCC`|`1 byte`|`0 ➜ 28`|
|ALICE_HP|`0xD0`|`1 byte`|`0 ➜ 28`|

### CHARACTER_SPRITE
*Sprite of the current character.*  
| Offset | Length |
|:---:|:---:|
|`0x68`|`2 bytes`|

| Possible value | Description |
|:---:| --- |
|`3376`|Marisa's regular sprite|
|`4096`|Marisa's Broom sprite|
|`3456`|Marisa's Reimu sprite|
|`3536`|Marisa's Remilia sprite|
|`3616`|Marisa's Youmu sprite|
|`3696`|Marisa's Reisen sprite|
|`3776`|Marisa's Cirno sprite|
|`3856`|Marisa's Sakuya sprite|
|`3936`|Marisa's Yuyuko sprite|
|`4016`|Marisa's Eirin sprite|
|`4176`|Alice's regular sprite|
|`4896`|Alice's Doll sprite|
|`4256`|Alice's Reimu sprite|
|`4336`|Alice's Remilia sprite|
|`4416`|Alice's Youmu sprite|
|`4496`|Alice's Reisen sprite|
|`4576`|Alice's Cirno sprite|
|`4656`|Alice's Sakuya sprite|
|`4736`|Alice's Yuyuko sprite|
|`4816`|Alice's Eirin sprite|

### LIVES
*Amount of lives.*  
| Name | Offset | Length |
|:---:|:---:|:---:|
|LIVES|`0xD4`|`1 byte`|

### MENU_PANE
*Character panes shown in the menu*  
| Name | Offset | Length |
|:---:|:---:|:---:|
|MENU_PANE|`0xDC`|`1 byte`|

| Possible value | Description |
|:---:| --- |
|`0`|no panes shown|
|`1`|Marisa's pane shown|
|`2`|Alice's pane shown|
|`3`|all panes shown|

### MENU_CURSOR
*Cursor position in the menu.*  
| Name | Offset | Length | Values |
|:---:|:---:|:---:|:---:|
|MENU_CURSOR_COL|`0x12C`|`1 byte`|`0 ➜ 1`|
|MENU_CURSOR_ROW|`0x12E`|`1 byte`|`0 ➜ 9`|

### MENU_TANK
*Tanks seen in the menu.*  
| Name | Offset | Length |
|:---:|:---:|:---:|
|MENU_TANK_SLOT_1|`0xDD`|`1 byte`|
|MENU_TANK_SLOT_2|`0xDE`|`1 byte`|
|MENU_TANK_SLOT_3|`0xDF`|`1 byte`|
|MENU_TANK_SLOT_4|`0xE0`|`1 byte`|

| Possible value | Description |
|:---:| --- |
|`0`|no tank|
|`1`|etank|
|`2`|star tank|
|`3`|double etank|

### IFRAMES
*Current character's invincibility frames. It will go to 120 upon getting hit and decrement by 1 on every frame.*  
| Offset | Length | Values |
|:---:|:---:|:---:|
|`0x128`|`1 byte`|`0 ➜ 120`|

### WEAPON_FLAG
*Ownership flags for regular boss weapons.*  
| Name | Offset | Length |
|:---:|:---:|:---:|
|REIMU_FLAG|`0xE1`|`1 byte`|
|REMILIA_FLAG|`0xE2`|`1 byte`|
|YOUMU_FLAG|`0xE3`|`1 byte`|
|REISEN_FLAG|`0xE4`|`1 byte`|
|CIRNO_FLAG|`0xE5`|`1 byte`|
|SAKUYA_FLAG|`0xE6`|`1 byte`|
|YUYUKO_FLAG|`0xE7`|`1 byte`|
|EIRIN_FLAG|`0xE8`|`1 byte`|

| Possible value | Description |
|:---:| --- |
|`0`|weapon is on Marisa|
|`1`|weapon is on Alice|
|`255`|weapon is on nobody|

### SPECIAL_WEAPON_FLAG
*Ownership flags for special weapons (broom and doll).*  
| Name | Offset | Length |
|:---:|:---:|:---:|
|BROOM_FLAG|`0xE9`|`1 byte`|
|DOLL_FLAG|`0xEA`|`1 byte`|

| Possible value | Description |
|:---:| --- |
|`0 ➜ 127`|special weapon enabled|
|`128 ➜ 255`|special weapon disabled|

### AMMO
*Ammo value for a certain weapon.*  
| Name | Offset | Length | Values |
|:---:|:---:|:---:|:---:|
|REIMU_AMMO|`0xEC`|`1 byte`|`0 ➜ 112`|
|REMILIA_AMMO|`0xF0`|`1 byte`|`0 ➜ 112`|
|YOUMU_AMMO|`0xF4`|`1 byte`|`0 ➜ 112`|
|REISEN_AMMO|`0xF8`|`1 byte`|`0 ➜ 112`|
|CIRNO_AMMO|`0xFC`|`1 byte`|`0 ➜ 112`|
|SAKUYA_AMMO|`0x100`|`1 byte`|`0 ➜ 112`|
|YUYUKO_AMMO|`0x104`|`1 byte`|`0 ➜ 112`|
|EIRIN_AMMO|`0x108`|`1 byte`|`0 ➜ 112`|
|BROOM_AMMO|`0x10C`|`1 byte`|`0 ➜ 112`|
|DOLL_AMMO|`0x110`|`1 byte`|`0 ➜ 112`|

### CHARACTER_WEAPON
*Weapon used by the current character.*  
| Offset | Length |
|:---:|:---:|
|`0x131`|`1 byte`|

| Possible value | Description |
|:---:| --- |
|`0`|no weapon|
|`1`|Reimu's weapon|
|`2`|Remilia's weapon|
|`3`|Youmu's weapon|
|`4`|Reisen's weapon|
|`5`|Cirno's weapon|
|`6`|Sakuya's weapon|
|`7`|Yuyuko's weapon|
|`8`|Eirin's weapon|
|`9`|Special weapon (either Broom or Doll)|

### CHECKPOINT
*Sets the checkpoint. Each stage has 3 checkpoints except Patchouli 6 (last stage) where the 3rd checkpoint doesn't exist.*  
| Offset | Length |
|:---:|:---:|
|`0xF478`|`1 byte`|

| Possible value | Description |
|:---:| --- |
|`0`|starting point|
|`1`|stage checkpoint|
|`2`|pre-boss checkpoint|
