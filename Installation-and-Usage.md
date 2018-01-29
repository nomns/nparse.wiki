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

## Controls
### General
 - **System Tray Icon - Right Click**
   - *Toggle nParse* - Toggles Log parsing on or off.
   - *Select EQ Log Directory* - Sets your EQ Log Directory then toggles *nParse* off then on.
   - *Maps* - Toggle visibility of the Maps window.
   - *Quit* - Cleanly exit `nParse`.

### Maps Parser
 - ☰ button - Left click to toggle the ability to resize, move, minimize, maximize window, or hide window (clicking the `X` will just hide the window.  To show again, right click on the system tray icon and then `Maps->Toggle`. 
 - **Mouse Wheel** - Zooms the current map in and out.
 - **Control Key** (_HOLD_) - Shows Hand cursor.  While holding control, you can move the map view by dragging.
 - **Right Mouse Button** - Shows Menu.
   - *Way Point* - Create or clear a temporary way point on map.
   - *Show* - Toggles visibility of items on the map.
   - *Load Map* - Manually load a map.