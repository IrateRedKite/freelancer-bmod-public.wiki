In order to keep things consistent when adding or modifying content, please take a look at the following guidelines:

## General

- Add completely new entries to the bottom of each ini file if it's possible to do so (Obviously this isn't possible everywhere, system ini files need entries in a certain order, for example)
- When adding new arch or equipment entries, prefix them with the branch prefix you're committing them to and then follow the vanilla naming scheme. For example `beagle_pi_elite2` for the Greyhound, or `beagle_ac2_01` (Light Autocannon) for two entries added to escalation-beagle. If these entries were being commited to escalation-challenge, they would be `challenge_pi_elite2` and `challenge_ac2_01` respectively.
- If it's not obvious, use comments (semicolons in ini files, double dash in thns) to show what you're doing.
- For things like equipment: Add new entries and try to avoid re-purposing existing entries!

## Strings

- Strings should be added into their respective dlls (escalation-challenge.dll, escalation-beagle.dll) depending on the branch you're committing to.
- Please check the string imports file before confirming and make sure you're not creating a conflict or overwriting and existing string.
- The ranges for escalation-beagle.dll are as follows:

| **Usage**                      | **Starting ID** | **Ending ID** | **Block Size** | **Notes**                                                                       |
|----------------------------|-------------|-----------|------------|-----------------------------------------------------------------------------|
| Gun and Missile Names      | 458754      | 460754    | 2000       | Includes ammunition                                                         |
| Gun and Missile Infocards  | 460755      | 462755    | 2000       | Includes ammunition                                                         |
| Turret Names               | 462756      | 464756    | 2000       | Includes ammunition                                                         |
| Turret Infocards           | 464757      | 466757    | 2000       | Includes ammunition                                                         |
| Engine and Power Names               | 466758      | 467158    | 400        |                                                                             |
| Engine and Power Infocards           | 467159      | 467559    | 400        |                                                                             |
| Shield Names               | 467560      | 467960    | 400        |                                                                             |
| Shield Infocards           | 467961      | 468361    | 400        |                                                                             |
| Ship Names                 | 468362      | 468762    | 400        |                                                                             |
| Ship Infocards             | 468763      | 469163    | 400        |                                                                             |
| Planet and Solar Names     | 469164      | 471164    | 2000       | Planet and solar infocards (includes wrecks, pretty much anything in space) |
| Planet and Solar Infocards | 471165      | 473165    | 2000       | Planet and solar infocards (includes wrecks, pretty much anything in space) |
| System Names               | 473166      | 473366    | 200        |                                                                             |
| System Infocards           | 473367      | 473567    | 200        |                                                                             |
| NPC Names                  | 473568      | 474568    | 1000       |                                                                             |
| NPC Rumors                 | 474569      | 475569    | 1000       |                                                                             |
| Misc Equipment Names       | 475570      | 477570    | 2000       | For mines, countermeasures, etc                                             |
| Misc Equipment Infocards   | 477571      | 479571    | 2000       | For mines, countermeasures, etc                                             |
| UI Elements                | 479572      | 480572    | 1000       | For any UI elements that get added                                          |
| Misc Strings               | 480573      | 482573    | 2000       | For anything that doesn’t fit anywhere else                                 |

## Folder Structure

- For completely new files (models, sounds, etc) please create a 'BMOD' folder in the respective sub-directory and place the files in there. For example `Audio\BMOD\Music\music_menu_tension.wav`