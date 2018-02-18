
### General
 - **System Tray Icon (<img src='https://i.imgur.com/cz1JcRG.png' width='20' height='20'>)- Right Click**
   - *Check For Updates* - Opens up https://github.com/nomns/nparse/releases in your browser.
   - *Select EQ Log Directory* - Sets your EQ Log Directory.
   - *Spells* - Toggle visibility of the Spells window.
   - *Maps* - Toggle visibility of the Maps window.
   - *Settings* - Opens Settings Window
   - *Quit* - Cleanly exit `nParse`.

### Maps Parser

*General Notes*:
1. The map files nParse uses are the same format that the in-game map client uses.  You can place your own map files into the `data/maps/map_files` directory.  Currently only maps with `.txt`, `_1.txt`, `_2.txt`, `_3.txt`, and `_4.txt` are loaded. For example, when you zone into "The Nektulos Forest," the following files (if they exist) will be loaded and displayed: `nektulos.txt, nektulos_1.txt, nektulos_2.txt, nektulos_3.txt, nektulos_4.txt`.  There are some very nice map packs out there that should be 100% compatible.

 - ☷ button - Left click to toggle the ability to resize, move, minimize, maximize window, or hide window (clicking the `X` will just hide the window.  To show again, right click on the system tray icon and then `Maps->Toggle`. 
 - **Mouse Wheel** - Zooms the map in and out.
 - **Control Key** (_HOLD_) - Shows Hand cursor.  While holding control key, you can move the map view by dragging.
 - **Right Mouse Button** - Shows Menu.
   - *Spawn Point* - Create, remove, or clear all spawn points.
     - Spawn Point can be reset by double clicking on it.
     - List of times can be found at: [https://wiki.project1999.com/Zone_Spawn_Timers](https://wiki.project1999.com/Zone_Spawn_Timers)
   - *Way Point* - Create or clear a temporary way point on map.
   - *Show* - Toggles visibility of items on the map.
   - *Auto Follow* - Toggles auto follow tracking of player location within Maps window.
   - *Load Map* - Manually load a map.

### Spells Parser

*General notes*:

1. The spell parser creates a wear off time based on when the spell lands(+- 1 second).  It looks like on the server, the spell will wear off on the tick after it wears off.  Due to this difference, `nParse`'s spell timer will finish -1 to 7 seconds before the server's.
2. Targets are tracked without knowing whether the target name is unique.  Due to this, if you are fighting 3 `a skeleton`, the buffs/debuffs will override the previous debuff on that target.
3. Currently, the spell cast duration is not taken into account when parsing a successful cast.  This means that in an environment in which another player's cast of the spell you are currently casting lands successfully between the time in which you start casting and your spell resists/lands, `nParse` will think their successful cast will be your cast and create a timer for the target and spell that landed first.  If this happens, your cast will not register.  This will be refined in future releases.
4. The icons used are the same format as used by the client.  If you have a different set of icons you use in your everquest client, override the spell images in the `data/spells` directory to get the spell icons you want.
5. When a player zones or logs, the durations of buffs on said player does not reduce, so buffs on yourself will look like they are lasting longer in game than the timer.  This is a known issue, but won't be tracked because it wouldn't be a feature that could be implemented for all targets.

 - ☷ button - Left click to toggle the ability to resize, move, minimize, maximize window, or hide window (clicking the `X` will just hide the window.  To show again, right click on the system tray icon and then `Spells->Toggle`. 
 - ⚙ button - Left click to toggle context menu for Spells.
   - _Change Level (#)_ - Click to change the current level of your character.
   - _Use PvP Formulas_ - Use the secondary formulas within the spells_us.txt.  Untested.
 - **Double-Click**:
   - *On Target Name*: Removes target and all spells associated with target.
   - *On Spell*: Removes spell from target.
 - **Mouse Wheel** - Scrolls spell list if scroll bar visible.
