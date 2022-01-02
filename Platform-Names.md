## Platforms Names
Platform names are used throughout RetroArcher and are a critical aspect of the code. Platform names will appear in the metadata, folder structure, and in the future be used to auto generate platform specific libraries (for users who would like separated libraries).

It is extremely important that your ROM folder has properly named platforms. The table below has the preferred platform name under the `RetroArcher` column. Common platform folder names from other front ends should be accepted as well. Some of the platform folder names from other front ends may not be working currently. If you find one that is not working as expected, please submit a [Bug Report](https://github.com/RetroArcher/RetroArcher.bundle/issues/new?assignees=&labels=&template=bug-report.md&title=) so we can fix it.

⚠️ Your ROM directory can exist anywhere, on any drive, except inside the Plex data directory. Do NOT place your roms inside `<plex data folder location>\Plex Media Server\Plug-in Support\Data\com.github.agents.retroarcher.retroarcher\media` or anywhere remotely close to this.

ℹ️ You can safely move your folder without the need to re-scan assuming the rest of the folder structure remains the same. This means you can move your ROM folder from `L:\Games\roms` to `G:\RetroArcher\games`, as an example, and everything with continue to work.

⚠️ Do not set rom directory to a specific platform, such as `L:\Games\roms\Sony PlayStation 2`... RetroArcher will not detect any games if you do this.

| RetroArcher                            | _Launchbox_<sup>[1](#1)</sup> | _RetroPie_<sup>[1](#1)</sup> | _Recalbox_<sup>[1](#1)</sup> | _Batocera_<sup>[1](#1)</sup> |
| -----------                            | ----------- | ----------- | ----------- | ----------- |
| 3DO Interactive Multiplayer            | ----------- | ----------- | ----------- | ----------- |
| Amstrad CPC                            | ----------- | ----------- | ----------- | ----------- |
| Arcade                                 | ----------- | ----------- | ----------- | ----------- |
| Arcade - Daphne                        | ----------- | ----------- | ----------- | ----------- |
| Arcade - FinalBurn                     | ----------- | ----------- | ----------- | ----------- |
| Arcade - MAME                          | ----------- | ----------- | ----------- | ----------- |
| Atari 2600                             | ----------- | ----------- | ----------- | ----------- |
| Atari 5200                             | ----------- | ----------- | ----------- | ----------- |
| Atari 7800                             | ----------- | ----------- | ----------- | ----------- |
| Atari 800                              | ----------- | ----------- | ----------- | ----------- |
| Atari Jaguar                           | ----------- | ----------- | ----------- | ----------- |
| Atari Jaguar CD                        | ----------- | ----------- | ----------- | ----------- |
| Atari Lynx                             | ----------- | ----------- | ----------- | ----------- |
| Atari ST                               | ----------- | ----------- | ----------- | ----------- |
| Atari XE                               | ----------- | ----------- | ----------- | ----------- |
| Cave Story Engine                      | ----------- | ----------- | ----------- | ----------- |
| ChaiLove Engine                        | ----------- | ----------- | ----------- | ----------- |
| ColecoVision                           | ----------- | ----------- | ----------- | ----------- |
| Commodore 64                           | ----------- | ----------- | ----------- | ----------- |
| Commodore 64 SuperCPU                  | ----------- | ----------- | ----------- | ----------- |
| Commodore 128                          | ----------- | ----------- | ----------- | ----------- |
| Commodore Amiga                        | ----------- | ----------- | ----------- | ----------- |
| Commodore PET                          | ----------- | ----------- | ----------- | ----------- |
| Commodore Plus 4                       | ----------- | ----------- | ----------- | ----------- |
| Commodore VIC-20                       | ----------- | ----------- | ----------- | ----------- |
| Doom Engine                            | ----------- | ----------- | ----------- | ----------- |
| Fairchild Channel F                    | ----------- | ----------- | ----------- | ----------- |
| GCE Vectrex                            | ----------- | ----------- | ----------- | ----------- |
| Lua Engine                             | ----------- | ----------- | ----------- | ----------- |
| Magnavox Odyssey 2                     | ----------- | ----------- | ----------- | ----------- |
| Mattel Intellivision                   | ----------- | ----------- | ----------- | ----------- |
| Microsoft DOS                          | ----------- | ----------- | ----------- | ----------- |
| Microsoft MSX                          | ----------- | ----------- | ----------- | ----------- |
| Microsoft MSX2                         | ----------- | ----------- | ----------- | ----------- |
| Microsoft MSX2 PLUS                    | ----------- | ----------- | ----------- | ----------- |
| Microsoft MSX TurboR                   | ----------- | ----------- | ----------- | ----------- |
| NEC PC-8801                            | ----------- | ----------- | ----------- | ----------- |
| NEC PC-9801                            | ----------- | ----------- | ----------- | ----------- |
| NEC PC-FX                              | ----------- | ----------- | ----------- | ----------- |
| NEC PC Engine                          | ----------- | ----------- | ----------- | ----------- |
| NEC PC Engine CD                       | ----------- | ----------- | ----------- | ----------- |
| NEC PC Engine SuperGrafx               | ----------- | ----------- | ----------- | ----------- |
| NEC TurboGrafx-16                      | ----------- | ----------- | ----------- | ----------- |
| NEC TurboGrafx-CD                      | ----------- | ----------- | ----------- | ----------- |
| Nintendo 3DS                           | ----------- | ----------- | ----------- | ----------- |
| Nintendo 64                            | Nintendo 64 | n64         | n64         | n64         |
| Nintendo DS                            | ----------- | ----------- | ----------- | ----------- |
| Nintendo Entertainment System          | ----------- | ----------- | ----------- | ----------- |
| Nintendo Famicom Disk System           | ----------- | ----------- | ----------- | ----------- |
| Nintendo Family Computer               | ----------- | ----------- | ----------- | ----------- |
| Nintendo Game and Watch                | ----------- | ----------- | ----------- | ----------- |
| Nintendo Game Boy                      | ----------- | ----------- | ----------- | ----------- |
| Nintendo Game Boy Advance              | ----------- | ----------- | ----------- | ----------- |
| Nintendo Game Boy Color                | ----------- | ----------- | ----------- | ----------- |
| Nintendo GameCube                      | ----------- | ----------- | ----------- | ----------- |
| Nintendo Pokemon Mini                  | ----------- | ----------- | ----------- | ----------- |
| Nintendo Super Famicom                 | ----------- | ----------- | ----------- | ----------- |
| Nintendo Super Famicom Satellaview     | ----------- | ----------- | ----------- | ----------- |
| Nintendo Virtual Boy                   | ----------- | ----------- | ----------- | ----------- |
| Nintendo Wii                           | ----------- | ----------- | ----------- | ----------- |
| OutRun Engine                          | ----------- | ----------- | ----------- | ----------- |
| Quake 1 Engine                         | ----------- | ----------- | ----------- | ----------- |
| Quake II Engine                        | ----------- | ----------- | ----------- | ----------- |
| Quake III Engine                       | ----------- | ----------- | ----------- | ----------- |
| Rick Dangerous Engine                  | ----------- | ----------- | ----------- | ----------- |
| RPG Maker                              | ----------- | ----------- | ----------- | ----------- |
| ScummVM                                | ----------- | ----------- | ----------- | ----------- |
| Sega 32X                               | ----------- | ----------- | ----------- | ----------- |
| Sega CD                                | ----------- | ----------- | ----------- | ----------- |
| Sega Dreamcast                         | ----------- | ----------- | ----------- | ----------- |
| Sega Game Gear                         | ----------- | ----------- | ----------- | ----------- |
| Sega Genesis                           | ----------- | ----------- | ----------- | ----------- |
| Sega Master System                     | ----------- | ----------- | ----------- | ----------- |
| Sega Mega Drive                        | ----------- | ----------- | ----------- | ----------- |
| Sega Naomi                             | ----------- | ----------- | ----------- | ----------- |
| Sega Pico                              | ----------- | ----------- | ----------- | ----------- |
| Sega Saturn                            | ----------- | ----------- | ----------- | ----------- |
| Sega SG-1000                           | ----------- | ----------- | ----------- | ----------- |
| Sega ST-V                              | ----------- | ----------- | ----------- | ----------- |
| Sharp X1                               | ----------- | ----------- | ----------- | ----------- |
| Sharp X68000                           | ----------- | ----------- | ----------- | ----------- |
| Sinclair ZX 81                         | ----------- | ----------- | ----------- | ----------- |
| Sinclair ZX Spectrum                   | ----------- | ----------- | ----------- | ----------- |
| SNK Neo Geo CD                         | ----------- | ----------- | ----------- | ----------- |
| SNK Neo Geo Pocket                     | ----------- | ----------- | ----------- | ----------- |
| SNK Neo Geo Pocket Color               | ----------- | ----------- | ----------- | ----------- |
| Sony PlayStation                       | ----------- | ----------- | ----------- | ----------- |
| Sony PlayStation 2                     | ----------- | ----------- | ----------- | ----------- |
| Sony PlayStation 3                     | ----------- | ----------- | ----------- | ----------- |
| Sony PSP                               | ----------- | ----------- | ----------- | ----------- |
| Star Trek Voyager Engine               | ----------- | ----------- | ----------- | ----------- |
| Super Nintendo Entertainment System    | ----------- | ----------- | ----------- | ----------- |
| Tapwave Zodiac                         | ----------- | ----------- | ----------- | ----------- |
| Thomson MO5                            | ----------- | ----------- | ----------- | ----------- |
| Tomb Raider Classic Engine             | ----------- | ----------- | ----------- | ----------- |
| Wolfenstein 3D Engine                  | ----------- | ----------- | ----------- | ----------- |
| WonderSwan                             | ----------- | ----------- | ----------- | ----------- |
| WonderSwan Color                       | ----------- | ----------- | ----------- | ----------- |

## ROMs
The ROMs should be placed within the platform folder. Generally speaking the files accepted by all the Retroarch cores of a specific system will be scanned by RetroArcher. One exception is `.bin` files for most platforms. These are typically ignored my RetroArcher in favor of `.cue` files.

## Platform specific folder structure
Some systems may have unique requirements. Refer to the following list.
* [[RPCS3|Configure-RPCS3#game-folder-structure)]]

### Footnotes
<a name="1">1</a>: Reference Only
