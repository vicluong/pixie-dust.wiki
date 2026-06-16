# Getting Started
As of right now, Maya 2025 is the default app for creating and assigning tasks. In the future, a standalone app will be developed.

As of right now, _**please save and publish by using the Save and Publish tools only.**_

Also, _**DO NOT USE THE SHOTGRID TOOLS WE USE NORMALLY.**_ We want to avoid influencing the ALA pipeline as much as possible. To distinguish between the two of them, Pixie Dust has a much simpler UI compared to ShotGrid.

## Maya
1. Create a new shelf called "PixieDust".

This can be done by clicking the cog icon at the left of the shelves and pressing "New Shelf".
<img width="900" height="300" alt="new_shelf" src="https://github.com/user-attachments/assets/a0c32603-0a9d-4d13-8436-0b788eecb1e7" />

2. Find the maya_tools folder.

This should be _/mnt/ala/mav/2026/sandbox/friday_short_film/pixie_dust/pixie-dust/schemas/maya_tools/_ for the ALA 2026 Friday short film.

3. Open up the Script Editor.

This can be done by either clicking the icon in bottom-left corner of the application 
OR 
Going into the following tabs: Windows -> General Editors -> Script Editor
<img width="950" height="500" alt="script_editor" src="https://github.com/user-attachments/assets/8d04d121-334f-45a0-80fd-e14fb12fd348" />

4. Drag maya_production_tool into bottom part of the Script Editor. 

Ensure that it is in Python. If it isn't you can change the interpreter by clicking the + button and selecting Python.
<img width="375" height="330" alt="new_interpreter" src="https://github.com/user-attachments/assets/8af639e5-d725-4437-be20-70f6521e540a" />

5. Click the Save Script to Shelf button at the top of the Script Editor window and name the shelf item "Pixie Dust."
<img width="650" height="330" alt="save_script" src="https://github.com/user-attachments/assets/35c0a9b8-897f-4d37-90e0-9f21c16522f9" />

6. Repeat steps 4 and 5 for maya_save_tool, maya_publish_tool, maya_import_tool, maya_reload_tool in the same folder.
Name these as "Save - Pixie Dust", "Publish - Pixie Dust", "Import - Pixie Dust" and "Reload- Pixie Dust" respectively.

## Creating Tasks
1. Select the Creation tab in the main Pixie Dust window.
2. Select either Assets or Sequence/Shot from the drop-down menu in the top-left of the window.
3. Type in a name for the type of folder you want to create.
4. Creating shots and shot tasks require that you select a sequence or shot department to the right.
All tasks/folders require a name. Tasks/folders should be in camel case such as these examples: "fireFx", "kingRobe", "shot0010"
## Assigning Tasks
1. Select the Assignment tab in the main Pixie Dust window.
2. Select either Assets or Sequence/Shot from the drop-down menu in the top-left of the window.
3. Select a user.
4. Select an asset/shot task. These tasks should be the items further to the right/the deepest children within the list.
5. Press either toggle assignment or toggle progress to change the state of assignment or progress respectively.
## Creating Files
1. Select the Production tab in the main Pixie Dust window.
2. Select either the Assets or Shots / Sequences tab depending on what you want to open.
3. Click on the task you want to see the version of on the left of the window.
4. Click New File.

Note: When creating a new file, you will be given a file that is the v0000 of that task. Save using the Save shelf tool to increment to v0001 afterwards.
## Opening Files
1. Select the Production tab in the main Pixie Dust window.
2. Select either the My Tasks, Assets or Shots / Sequences tab depending on what you want to open.
3. Click on the task you want to see the version of on the left of the window.
4. Click on the version of the task you want to open.
5. Click Open File.
## Saving
1. Select Save tool in your shelf. 
2. Choose a file version by using checking the checkbox to get the next available version or unchecking it to select your own version.
3. Press the Save button.
### Flow Error When Saving
You might encounter related to Flow Production Tracking/PTR/Tank. This is just because your current scene isn't a part of the normal ALA pipeline. Your work should be saved just fine so you can ignore that error.
## Publishing
1. Select Publish tool in your shelf. 
2. Choose what files you want to export by clicking their checkboxes.
Note that some files, like ".mb for Maya, will always remain checked.
3. Press the Publish button.
## Reloading
This tool should be used if there is a problem with the pipeline. If this fails, restart your DCC.
1. Select Publish tool in your shelf. 
2. Choose what files you want to export by clicking their checkboxes.
Note that some files, like ".mb for Maya, will always remain checked.
3. Press the Publish button.
# Troubleshooting
## General
Use the Reload tool before anything else.

Try restarting your DCC if that fails.

Should all else fail, you can work within the manual folders.

_**AVOID CHANGING THE NAMES OF THINGS.**_ Just create another version of it under a different name rather than renaming.
## What happens if there aren't folders for my task?
Ask the production team to make one for you. They know the proper naming system so don't name it yourself. For the meantime, there is a manual folder next to the assets and sequences folders in _/mnt/ala/mav/2026/sandbox/friday_short_film/03_production/_

## What do I do if I have files I worked on but not through Pixie Dust?
For all tasks, there is a separate folder beside `wip` and `publishes` called `manual`. Place it in there. There will be UI in the future to see those files in the main production UI but for now there is none. 

You could try manually renaming it yourself to fit the next available version within wip but I would advise against it. Ask your TDs or producers to do that for you. DO NOT change anything else.
