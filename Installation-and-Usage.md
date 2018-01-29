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

      > Example snippet from my log file with `Log=TRUE` set:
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
 
      > Example Location Macro with `Sense Header` set to your first ability on the `Abilities Page <Ctrl + A>`:
      > ```
      >/loc
      >/doability 1
      >```

