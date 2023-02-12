This guide briefly goes over how to add new namecards and infocards.

## Allocating new strings

1. Make sure your desired infocard is free and conforms to the string allocation table in the [style guide](guides/style-guide).
2. Add your namecards and infocards at the bottom of the `infocard-import.xml` file.
3. Commit your changes to `infocard-import.xml`! The next time your branch is merged into `escalation-beagle` your infocard allocations will be merged into escalation-strings.dll as well

### Notes

* Lines starting with ; are ignored.
* If <text> includes a "\n" then this will be replaced with a newline character 0x0A in the dll. This allows newlines to be for news and NPC names.
* Empty infocards without appropriate xml tags are treated as illegal.
* Infocards that do not start and end with < > characters are treated as illegal. 
* News items should be in NAME sections.
* Conflicting NAME and INFOCARD IDS numbers are not permitted.

## Writing to escalation-strings.dll

You should only do this if:

- You need to view your infocards ingame before committing them to infocard-import.xml.
- You're merging a branch into master.

1. Open FLInfocardIE from the TOOLs directory of the freelancer-escalation folder.
2. Make sure that the Freelancer Path field is pointing to the escalation folder.
3. Hit 'Load' then 'Import' and select `infocard-import.xml`
4. Check the logs for errors. If there are any present, re-load them and then re-import `infocard-import.xml`
5. Hit save. In git you'll notice that FLInfocardIE has 'changed' a large number of dll files and created backups. Delete or discard these, keeping only escalation-strings.dll
6. Unless you're merging into master, **DO NOT** commit your dll changes to your branch. Merge requests including dlls will not be accepted into the main branch.