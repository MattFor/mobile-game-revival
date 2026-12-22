# Mobile Game Revival

[![CI](https://github.com/MattFor/mobile-game-revival/actions/workflows/ci.yml/badge.svg)](https://github.com/MattFor/mobile-game-revival/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

Old mobile games made playable again on Linux and current Android phones: an index of the tools for each game.

![One shot of each game: a katana slash in Samurai vs Zombies Defense 2, a street fight in Contract Killer: Zombies 2, the first landscape cards in Card Wars, and Clumsy Ninja on an Android phone](docs/images/mobile-game-revival.png)

## Features

| Game                                                                          | Repository                                                                                              | What it gives                                          |
|-------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------|--------------------------------------------------------|
| Samurai vs Zombies Defense 1 and 2                                            | [samurai-vs-zombies-tools](https://github.com/MattFor/samurai-vs-zombies-tools)                         | Wine launcher, save sync, Glu coins, free store        |
| Adventure Time: Card Wars                                                     | [card-wars-tools](https://github.com/MattFor/card-wars-tools)                                           | Linux launcher and Android build recipe                |
| Clumsy Ninja                                                                  | [clumsy-ninja-patch](https://github.com/MattFor/clumsy-ninja-patch)                                     | Touch fix, 60 or 120 fps, free store, save backup      |
| Contract Killer 1, Zombies 1 and 2                                            | [contract-killer-tools](https://github.com/MattFor/contract-killer-tools)                               | Wine launchers, offline in firejail                    |
| Frontline Commando: D-Day                                                     | [frontline-commando-d-day-patch](https://github.com/MattFor/frontline-commando-d-day-patch)             | High-DPI aim sensitivity patch for Android             |
| Juggernaut: Revenge of Sovering                                               | [juggernaut-revenge-of-sovering-tools](https://github.com/MattFor/juggernaut-revenge-of-sovering-tools) | Android 17 Armbat fix and verified installer           |
| Grabatron                                                                     | [grabatron-tools](https://github.com/MattFor/grabatron-tools)                                           | Verified Android installer and Linux launcher          |
| Run Sackboy! Run!                                                             | [run-sackboy-run-tools](https://github.com/MattFor/run-sackboy-run-tools)                               | One app for 64-bit phones, built from your own copy    |
| Tiny Troopers 1 and 2                                                         | [tiny-troopers-tools](https://github.com/MattFor/tiny-troopers-tools)                                   | Android installer (native ARM64 and Armbat)            |
| Carmageddon (PC original)                                                     | [carmageddon-tools](https://github.com/MattFor/carmageddon-tools)                                       | One app for 64-bit phones, built from your own PC copy |
| Carmageddon (2013), Pixel Mall, Sky Gamblers: Rise of Glory and Zombie Farm 2 | [android-game-ports](https://github.com/MattFor/android-game-ports)                                     | Rebuilds for 64-bit phones, save backup                |

No repository holds game files. Each guide links to the community build to download.

- [docs/wine.md](docs/wine.md): running Windows builds under Wine.
- [docs/android.md](docs/android.md): what stops old games on current Android phones.

## Install

Each repository stands alone and installs the same way:

```sh
git clone https://github.com/MattFor/samurai-vs-zombies-tools
cd samurai-vs-zombies-tools
./install
```

`./install` links commands into `~/.local/bin`. `./install --remove` removes them.

## License

MIT, see [LICENSE](LICENSE). By [MattFor](https://github.com/MattFor).
