<h1 align="center">
<img src="io.github.kyuyrii.zordeer.svg" width="140" height="140">
  <br>
  Zordeer
</h1>

<p align="center">
  A Windows game invoker
</p>

<h1 align="center">
<a href="https://snapcraft.io/zordeer">
    <img width='180' alt="Get it from the Snap Store" src="https://snapcraft.io/en/dark/install.svg" />
  </a>
<a href="https://flathub.org/apps/io.github.kyuyrii.zordeer">
    <img width='168' alt='Get it on Flathub' src="https://flathub.org/api/badge?locale=en"/>
  </a>
</h1>

<p align="center">
  <img width="842" height="483" src="metainfo/zordeer_lubuntu.png" />
</p>

## What is Zordeer?
An app that uses Wine and/or Proton along with UMU to launch Windows games.

It's built with PySide6, uses only QtWidgets to integrate well with LXQt, and consequently with KDE.

It does not have integration with any game store.


## About paths

Zordeer uses the `$HOME/App/Zordeer` folder by default, with the exception of the Flatpak version.

In Snapd, if the `home` plug is disconnected, `$SNAP_USER_COMMON/App/Zordeer` will be used.

In the code, `zordeer_dir` is used to correct paths, but it can cause problems if the files are pointing to an existing `zordeer_dir` that is not the current `zordeer_dir`.

In Flatpak, Zordeer uses `$HOME/.var/app/io.github.kyuyrii.zordeer/data/Zordeer`, but the `zordeer-settings.toml` file is located in `$HOME/.var/app/io.github.kyuyrii.zordeer/config/Zordeer/config`.

## About document portal

The Document Portal is automatically used in Snapd and Flatpak when there is no direct path access.

Using it in the shortcut manager doesn't cause any problems.

However, it can cause problems when running games and installers.

If you want to use the Document Portal paths when running installers, I recommend using the `Run in prefix` function.

## About the Run in prefix function

This function allows you to run Wine tools: winecfg, control, explorer, and notepad.

It's possible to select a folder instead of just the executable files within it.
This is useful if you want to run an installer via the Document Portal and it needs to access other files in the same folder.

The automatic execution function allows you to run installers without needing to interact with them; it's useful for games with multiple DLCs, such as Potion Permit. Not all installers support this.

## About drag and drop

Drag and drop is used in 3 places.

In the main window, only 1 file can be dropped. An invocation will be created automatically, defining the name based on the file; if the folder `drive_c` is in the file path, the prefix will be defined based on it.
If a dropped file has the same name as an existing invocation, `Create invocation` will open.

In Run in prefix and Create multiple invocations, it is possible to drop several files or folders. Files being added to the list does not automatically mean that Zordeer has access to them; in Snapd and Flatpak it may lack the necessary permissions.

## About arguments and environmental variables

You can see the available options when running Zordeer by adding `--help` after the command.

```
Arguments:
  --list-invocations                    List the existing invocations.
  --start-invocation NAME               Start a specific invocation, enclose the NAME in double quotes or normalize it.
  --start-random-invocation             Start a random invocation
  --stop-and-start-invocation NAME      Stop the current invocation and start a specific invocation.
  --stop-and-start-random-invocation    Stop the current invocation and start a random invocation
  --stop-invocation                     Stop the current invocation.
  --toggle-window                       Show or hide the main window
  --close-zordeer                       Stop the current invocation and close Zordeer.
  --help                                Show this help message

Environment variables:
  ZORDEER_HOME_DIR                      Defines where Zordeer will create the App/Zordeer folder.
  ZORDEER_DISABLE_UMU                   Set the value to '1' to disable the use of UMU.
  ZORDEER_INVOCATION_LOG                Set the value to '1' to create .log files in subfolders of Zordeer/log.
```

## About translations

Zordeer translations are `.toml` files; they can be viewed and edited with common text editors.

To test translations, add them to `$HOME/App/Zordeer/translation` or `$HOME/.var/app/io.github.kyuyrii.zordeer/data/Zordeer/translation` if you are using the Flatpak version.

## Zordeer caller

`zordeer-caller` is just a small script that can be used by apps like `rofi` to list existing invocations, show or hide the Zordeer window, start a random invocation, stop an invocation, and close Zordeer.

I used emojis instead of text so that these options don't appear in the search.

`zordeer-caller` uses arguments that don't ask the user for confirmation before stopping the current invocation to start another.

The idea is that it will be called via a keyboard shortcut, with the argument of the app that will be used, for example, `zordeer-caller --rofi`

## About dependencies and build

Zordeer itself only needs to have PySide6 available on the system.

On Ubuntu 26.04, the necessary packages are:
```
make python3-pyside6.qtwidgets python3-pyside6.qtcore python3-pyside6.qtgui python3-pyside6.qtnetwork python3-pyside6.qtdbus
```

The default `PREFIX=` is `$HOME/.local`

To install, use the `make` command.

To install with `zordeer-caller`, use `make INSTALL_ZORDEER_CALLER=1`.

To uninstall, use `make uninstall`.

## About Wine
Games run via Wine may require GStreamer packages that are not installed by default.

If you are not using a Snap or Flatpak version, it is a good precaution to install the packages equivalent to those found in Ubuntu 26.04:
```
gstreamer1.0-plugins-base gstreamer1.0-plugins-good gstreamer1.0-plugins-bad gstreamer1.0-plugins-extra gstreamer1.0-plugins-ugly gstreamer1.0-libav gstreamer1.0-vaapi gstreamer1.0-gl libgstreamer1.0-0 libgstreamer-gl1.0-0 libgstreamer-plugins-base1.0-0 libgstreamer-plugins-bad1.0-0 libgstreamer-plugins-extra1.0-0 libsdl2-classic libsdl2-2.0-0 libsdl3-0
```

## About other things
The app icon came from <a href="https://www.svgrepo.com" target="_blank">SVG Repo</a>

The arts and icons are sourced from SteamGridDB. An API key must be added to the Zordeer settings.

It's possible to add a GitHub token in the Zordeer settings to avoid the 403 error.
