Updated for v0.2.2.

# Installation
1. Download latest [Release](https://github.com/nomns/nparse/releases)
2. Unzip contents into it's own directory.
3. Execute `nparse.exe`.

# Usage

## Initial Run
1. Set Everquest Log directory location.
   - Start `nParse` by executing `nparse.exe`. Right click on the *nParse* icon which should be found in your System Tray and choose `Select EQ Logs Directory`.  Choose the `Logs` directory found within your Everquest installation directory.
2. Turn on Logging within your Everquest client.
   - Temporarily: Type `/log on` within your everquest client.
   - Permanently: Close your Everquest client.  Edit `eqclient.ini` (or the `.ini` file specified by your WinEQ2 which defaults to `eqclient.ini`) which can be found in your Everquest installation directory.  Search `eqclient.ini` for `Log=` and make sure it reads `Log=TRUE`.  Save `eqclient.ini` and reload your client.

      > Example snippet from my `eqclient.ini` file with `Log=TRUE` set:
      > ```
      >...
      >WidthWindowed=1920
      >HeightWindowed=1080
      >[Defaults]
      >Log=TRUE
      >WindowedMode=FALSE
      >Sound=TRUE
      >...
      >```
3. Create a Location Macro in your `Socials Page <Ctrl + O>` and place it on a *hotbar*.  To make things simple, you can bind the *hotbar* button that you placed your Location Macro in to one of the same keys you use to move in the `Options Window <Alt + O>` under the `Keys` tab.
 
      > Example Location Macro with `Sense Heading` set to the first ability on the `Abilities Page <Ctrl + A>`:
      > ```
      >/loc
      >/doability 1
      >```

4. Set your current Map (on first run, West Freeport will be default map).
   - If the above steps are taken, `nParse` should automatically load maps for the zones you zone into.  The last zone you were in is also saved.  If you log over to another character or start in a zone which is not saved as the last zone, you will have to manually tell `nParse` which zone to initially load. Once you zone, it will continue to automatically load maps.
   - To manually load a map into the `Maps` window, right click on the map and choose `Load Map`.  From the dialog that pops up, choose the zone you want to load and click `OK`.

### General
 - **System Tray Icon - Right Click**
   - *Check For Updates* - Opens up https://github.com/nomns/nparse/releases in your browser.
   - *Select EQ Log Directory* - Sets your EQ Log Directory.
   - *Spells* - Toggle visibility of the Spells window.
   - *Maps* - Toggle visibility of the Maps window.
   - *Quit* - Cleanly exit `nParse`.

### Maps Parser

*General Notes*:
1. The map files nParse uses are the same format that the in-game map client uses.  You can place your own map files into the `data/maps/map_files` directory.  Currently only maps with `.txt`, `_1.txt`, `_2.txt`, `_3.txt`, and `_4.txt` are loaded. For example, when you zone into "The Nektulos Forest," the following files (if they exist) will be loaded and displayed: `nektulos.txt, nektulos_1.txt, nektulos_2.txt, nektulos_3.txt, nektulos_4.txt`.  There are some very nice map packs out there that should be 100% compatible.
2. When Maps receives a location update in your log, it will currently auto-center on your location.  This will be able to be toggled on/off in the future.

 - ☰ button - Left click to toggle the ability to resize, move, minimize, maximize window, or hide window (clicking the `X` will just hide the window.  To show again, right click on the system tray icon and then `Maps->Toggle`. 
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

1. The spell parser creates a wear off time based on when the spell lands(+- 1 second).  It looks like on the server, the spell will wear off on the tick after it wears off.  Due to this difference, `nParse`'s spell timer will finish 0-5 seconds before the server's.
2. Targets are tracked without knowing whether the target name is unique.  Due to this, if you are fighting 3 `a skeleton`, the buffs/debuffs will override the previous debuff on that target.
3. Currently, the spell cast duration is not taken into account when parsing a successful cast.  This means that in an environment in which another player's cast of the spell you are currently casting lands successfully between the time in which you start casting and your spell resists/lands, `nParse` will think their successful cast will be your cast and create a timer for the target and spell that landed first.  If this happens, your cast will not register.  This will be refined in future releases.
4. The icons used are the same format as used by the client.  If you have a different set of icons you use in your everquest client, override the spell images in the `data/spells` directory to get the spell icons you want.
5. When a player zones or logs, the durations of buffs on said player does not reduce, so buffs on yourself will look like they are lasting longer in game than the timer.  This is a known issue, but won't be tracked because it wouldn't be a feature that could be implemented for all targets.

 - ☰ button - Left click to toggle the ability to resize, move, minimize, maximize window, or hide window (clicking the `X` will just hide the window.  To show again, right click on the system tray icon and then `Spells->Toggle`. 
 - ⚙ button - Left click to toggle context menu for Spells.
   - _Change Level (#)_ - Click to change the current level of your character.
   - _Use PvP Formulas_ - Use the secondary formulas within the spells_us.txt.  Untested.
 - **Double-Click**:
   - *On Target Name*: Removes target and all spells associated with target.
   - *On Spell*: Removes spell from target.
 - **Mouse Wheel** - Scrolls spell list if scroll bar visible.
