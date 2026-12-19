# Old games on current Android phones

Four things stop an old game on a current phone, spoil its controls or cost you its progress.

## Phones that run only 64-bit apps

- Many current phones run 64-bit ARM code only. A package that has only `armeabi-v7a` libraries does not start there.
- Check the phone: `adb shell getprop ro.product.cpu.abilist`.
- Check the package: the folders in `lib/` of the APK.
- An emulator is not proof. An old game can refuse to start in one and still run on the phone.

## Saves under `Android/data`

- Most of these games keep the save in `/sdcard/Android/data/PACKAGE/files`.
- adb reads and writes there only where the Android release and the group of the file allow it.
- A folder that the game made with its own group is closed to adb, to USB file transfer and to file managers.
- To replace a save, write into the file that exists: `cat new > old`. A file that adb makes belongs to the shell user, and the game cannot open it.
- Stop the game first with `am force-stop PACKAGE`. A game that runs writes its own copy back.
- On a phone with a second user, such as a secure folder, pass `--user 0` to `pm` and `am`.

## A touch lands off its target

- Android keeps a full-screen window below a camera cutout unless the app asks for the cutout area.
- An old game that draws at the size of the whole display is then squeezed into the smaller window. The touch position is not squeezed, so a touch lands above the finger.
- Check: `adb shell dumpsys window windows` shows the frame of the game window. It is shorter than the display.
- Fix: set the cutout mode of the game window to `shortEdges`. [clumsy-ninja-patch](https://github.com/MattFor/clumsy-ninja-patch) does it with one small class in an added `classes2.dex`.

## A new signature costs the data

- A patched package has a different signature. Android installs it only after you remove the original, and that deletes the data of the game.
- Copy the save out first, where a route exists.
- Keep the keystore. A later patched copy must have the same signature to install over the first one.
- `adb backup` can copy the files of a build that is debuggable and allows backup. The copy from the store usually allows neither.
- `adb backup` skips an app that was force-stopped. Start the game and leave it with the Home key first.
