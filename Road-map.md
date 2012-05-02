## Write the User Manual

##Road-map for version 1.3 (bold when done)
_Major :_
* Campaign functionality:
 * a .gmc savefile, archive on the same format as new .gma containing : campaign file .xml, all scenarii .xml (old .gma), 3 folders (musique, sound, picture) containing the files
 * a campaign function to include / exclude a scenario from the campaign
 * a campaign window/onglet on the main window, independent of the scenario containing the campaign informations, the list of the scenarii and showing the campaign notes
 * a campaign note item available in the main window 
* add a campaign note tab in the note widget

##Road-map for version 1.2 (bold when done)
_Major :_

* Undo / redo, must be decided if managed globaly over all the soft or specified by widget
* change the .gma as an archive containging all the required files, and with this new file format a conversion subroutine:
 * archive containing the xml save data (old .gma)
 * 3 folders : sound, music, pictures
* add 2 fields in the scenario data: the title (independent of the file save name) and a short description of the scenario


_Minor :_

* shortcut to change the states of items, to expand of collapse the tree, + action to open menu
* a new menu entry to choose the language manualy
* drag & drop for the characters
* auto-filling the editing fields when editing an item
* add a new menu entry: Tools, including a basic (very basic) dice simulator and the combat widget

##Road-map for the version 1.1
* **loop button for the "Music widget"**
* **Creating 2 different item for the sound: sound and music, with a control on the sound size** (in fact, it only checks the size)
* **Interface menu**
* **keyboard shortcuts (+ to add an item for exemple)**
* **"recent file open" entry menu, involving a config file**
* **change .xml for .gma save file**
* **Picture item with full screen showing option**
* **do not show (or desactivate) unavailable actions, and doc it via status tip**
* BONUS: undo - redo 



##Road-map for the version 1.0
* **scenario, background, music and sounds: deployable tree, possibility to add, delete, drag & drop the items, and change their states**
* **music and sounds: playable sounds by double click**
* **notes: minimalist text editor**
* **characters: list of characters, possibility to add, remove and move characters, and change characteristics (inside a character)**

**For all, possibility to save and load from xml save files.**
**Linux**, MacOSX **and Windows must be supported**
