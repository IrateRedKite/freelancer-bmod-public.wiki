Console is a plugin created by Adoxa that makes use of the multiplayer chat interface to enter commands. It's installed by default in Freelancer Escalation, and works in the single-player testing mode only.

Commands that move the ship do not autosave ("launch" being the exception). They also make no test of the destination, so if you end up in the middle of a sun, you'll promptly explode.  The "jump" and "system" commands will treat an initial digit, minus sign or comma as a position; anything else is taken as an object.

### Line Editing

Additional functionality has been added to input boxes.  These work in MP, too.

- **Ctrl+Left**: move to the start of the current/previous word
- **Ctrl+Right:** move to the start of the next word
- **Ctrl+Backspace:** delete to the start of the current/previous word
- **Ctrl+Delete:** delete to the start of the next word
- **Ctrl+Home:** delete to the start of the line
- **Ctrl+End:** delete to the end of the line

A word consists of alphanumerics and the underscore ("_").  For the chat, a history of commands is stored (but not single-character commands).

- **Up:** select the previous command
- **Down:** select the next command
- **Ctrl+Up:** search for the previous command matching up to the cursor
- **Ctrl+Down:** search for the next command matching up to the cursor

In SP, a blank line is stored as part of the history; it is ignored in MP. In MP, a search can be started on a blank line (to find the first/last command), but otherwise the line must start with a dot (".") or slash ("/") for the history keys to work.

If your input boxes have a flashing "A", Left and Right do not work (apparently due to double-byte character set support).  If you only use English text, add "NoIme" to your Freelancer shortcut to remove it (it's done automatically if you're not using DBCS).

### Command List
#### Game
| Command  | Function                     | Shortcuts | Notes |
|----------|------------------------------|-----------|-------|
| autosave | Autosaves the game           |           |       |
| autoload | Loads the latest autosave    |           |       |
| save     | Quicksaves the game          |           |       |
| load     | Load the latest non autosave |           |       |
| play     | Plays the specified sound    |           |       |
#### Base
| Command | Function                            | Shortcuts | Notes |
|---------|-------------------------------------|-----------|-------|
| launch  | Launches the player ship into space |           |       |
| park    | Stashes your current ship                      |           |       |
| drive   | Equips the specified ship from your stash                                    |           |       |
| xfer    | Transfers equipment and commodities from the specified ship from your stash                                    |           |       |
| sell    | Sells the specified ship from your stash                                    |           |       |
| hitch   | Moves you to the specified base if you have no ship equipped                                    |           |       |
#### Move
| Command | Function                                            | Shortcuts | Notes |
|---------|-----------------------------------------------------|-----------|-------|
| jump    | Jumps to the selected object                        | j         |       |
| pos[r]  | Jumps to the specified position in space            |           |       |
| rot[r]  | Rotates the ship to the specified position in space |           |       |
| base    | Jumps to the specified base                         |           |References the [base ids](reference/base-ids) list|
| system  | Jumps to the specified system                       | s         |References the [system ids](reference/system-ids) list|
#### Ship
| Command | Function                             | Shortcuts | Notes |
|---------|--------------------------------------|-----------|-------|
| cpsd    | Adjusts cruise speed                 |           |       |
| cacc    | Adjusts cruise charge time           |           |       |
| anim    | Players the specified ship animation |           |       |
| ghost   | Turns clipping on and off            |           |       |
| godmode | Enables god mode                     |           |       |
#### HUD
| Command | Function                                                            | Shortcuts | Notes   |
|---------|---------------------------------------------------------------------|-----------|---------|
| ntb     |Turn non-targeted brackets on or off|           |         |
| show    | Reveals the entire navmap                                           |           |         |
| zoom    | Changes the zoom time on the navamp to the specified length of time |           | Seconds |
#### Player
| Command | Function                                                                | Shortcuts | Notes   |
|---------|-------------------------------------------------------------------------|-----------|---------|
| cash    | Sets the player’s cash to the specified value                           |           |         |
| rep     | Sets the player’s rep to the specified value with the specified faction |           | -1 to 1. References the [faction ids](reference/faction-ids) list. |
| ships   | Lists your stashed ships                                                                        |           |         |