# Windows builds under Wine

`svz` and `contract-killer` start Windows builds of old mobile games. Both set Wine up in the same way.

## A prefix of its own

- Each set of games has a Wine prefix inside its game folder, never `~/.wine`.
- After `wineboot -i`, the launcher removes the `Z:` drive from `dosdevices`. It replaces each link in `drive_c/users` with a real folder. Both lead into the home folder.
- It writes `disable` into `.update-timestamp`. If it did not, the next Wine upgrade would update the prefix and put the links back.
- `WINEDLLOVERRIDES='winemenubuilder.exe=d;mscoree=d;mshtml=d'` stops the menu entries of Wine and its Mono and Gecko installers.
- Wine is not a sandbox. The prefix only removes the easy paths to your files.

## One monitor

- Wine treats several monitors as one screen. A fullscreen game then covers all of them.
- The launchers start the game inside gamescope, at the size of the primary monitor from `xrandr --current`.
- They set `ENABLE_GAMESCOPE_WSI=0`. With an NVIDIA driver, gamescope crashes without it.
- `-w` starts the game in a window, without gamescope.

## A jail for unsigned builds

`contract-killer` also runs each game in firejail, because its builds are unsigned programs from release pages.

- `--net=none` leaves only the loopback interface.
- The game gets a home with none of your files, and a `/tmp` of its own.
- Each jail has its own Wine server. A lock keeps two games off the one prefix.
- The jail does not hide the X server, `/run/user`, or the files outside the home folder that your user can read.
