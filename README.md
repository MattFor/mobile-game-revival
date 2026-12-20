# Mobile Game Revival

[![CI](https://github.com/MattFor/mobile-game-revival/actions/workflows/ci.yml/badge.svg)](https://github.com/MattFor/mobile-game-revival/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

Old mobile games made playable again on Linux and current Android phones: an index of the tools for each game.

![One shot of each game: a katana slash in Samurai vs Zombies Defense 2, a street fight in Contract Killer: Zombies 2, the first landscape cards in Card Wars, and Clumsy Ninja on an Android phone](docs/images/mobile-game-revival.png)

## Features

| Game                                              | Repository                                                                      | What it gives                                                                                  |
|---------------------------------------------------|---------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------|
| Samurai vs Zombies Defense 1 and 2                | [samurai-vs-zombies-tools](https://github.com/MattFor/samurai-vs-zombies-tools) | A launcher for the community Windows builds under Wine, save sync with a phone, and Glu coins  |
| Adventure Time: Card Wars                         | [card-wars-tools](https://github.com/MattFor/card-wars-tools)                   | A launcher for the native Linux build of the community port, and a build recipe for Android    |
| Clumsy Ninja                                      | [clumsy-ninja-patch](https://github.com/MattFor/clumsy-ninja-patch)             | A patch for your own Android copy: a touch fix, 60 or 120 frames per second, and a save backup |
| Contract Killer, Contract Killer: Zombies 1 and 2 | [contract-killer-tools](https://github.com/MattFor/contract-killer-tools)       | A launcher for the community PC ports under Wine, offline in a jail                            |

No repository holds game files. Each guide links to the community build to download.

Two pages here hold what the games share:

- [docs/wine.md](docs/wine.md): how the launchers run a Windows build under Wine.
- [docs/android.md](docs/android.md): what stops an old game on a current Android phone, and what to do.

## Install

Each repository stands alone and installs the same way:

```sh
git clone https://github.com/MattFor/samurai-vs-zombies-tools
cd samurai-vs-zombies-tools
./install
```

`./install` links the commands into `~/.local/bin`. `./install --remove` takes them out again.

## License

MIT, see [LICENSE](LICENSE). By [MattFor](https://github.com/MattFor).
