# Workflow
This is the procedure of `ERPLoader` for those who wish to know:
1. Find all `*.original` (or whatever backup extension is set in settings). Remove modded file and rename `*.orignal`.<br/>
Eg. If `ferrari.erp.original` is found, delete `ferrari.erp` file -> rename `ferrari.erp.original` to `ferrari.erp`
1. For each mod found, copy all files which are not in `*.erp` folders to their corresponding game folders. Files that already exist will be backed up.
1. For each `*.erp` folder found in each mod:
   1. Backup ERP file
   1. Import pkgs, textures and xml files to corresponding ERP file in game folder
1. For each entry in `FindReplace.json` file, search and replace texts based on the task specified.
1. Start the game
1. Wait for game to exit
1. Do Step 1 (cleanup)

If for some reason you close ERPLoader window while playing, you can run:

    ERPLoader.exe /cleanOnly
to restore backed up files without starting to modify again (run only step 1). There should be a file called `Cleanup.bat` which executes the command above in your folder.

## Notes
Mods are sorted by name (folder name) before being loaded. This means:
1. 00_first_mod
1. 01_second_mod_loaded
1. am_i_third

You can use this to make a mod load before others