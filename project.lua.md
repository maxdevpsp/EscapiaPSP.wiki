**"project.lua" is the project file for the game that contains information for the game and GUI adjustments.**  
**A reference copy is provided with the engine via the "A room." project.**

## Overview

`NAME` - The game's full proper name.  

`AUTHOR` - The game's author.  

`VERSION` - The game's version.  

`DESCRIPTION` - The game's description (only visible in the Main Menu).  

`FOLDER_NAME` - The game's folder name in **_lowercase_** (for `"A room."` it's `"demo"`).  

`LANG` - A table that contains language file paths for each language.  
**The formatting is:** `en = "en.lua"`  

`STARTING_FRAME` - The _frame_ that the engine executes first when the game is launched.

`SECTIONS` - A list of sections in the game.   
**The formatting is:** `{"test", ...}`, where `"test"` is `mods/game/sections/test.lua`.  

`STARTING_SECTION` - The ID of the starting **_section_**.  
`STARTING_ROOM_ID` - The ID of the starting **_room_**.  

`GUI_FONT` - The game's primary font in **.pgf**  

`GUI_CURSOR`
* `IMG`
* `PROPERTIES`
  * `X`
  * `Y`
  * `SPEED`
  * `BOUND`
* `HITBOX`
  * `X`
  * `Y`
  * `W`
  * `H`

`GUI_DIALOGUE`
* `IMG`
* `PROPERTIES`
  * `X`
  * `Y`
  * `ALIGN`
* `TEXT`
  * `X`
  * `Y`
  * `ALIGN`

`GUI_POINTERS`
* `IMG`
* `X`
* `Y`

`SND_SWITCH`/`SND_DISCARD`
* `SRC`
* `VOLUME`
