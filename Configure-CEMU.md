### CEMU
The majority of information required for using CEMU can be found on their website. Here is a basic map of the most important sections of their site to make things a little easier for you.

[Home Page](https://cemu.info/) |
[Compatibility](http://compat.cemu.info/) |
[Download](https://cemu.info/#download) |
[Community](https://cemu.info/community.html) |
[FAQ](https://cemu.info/faq.html) |
[Wiki](http://compat.cemu.info/wiki/Main_Page) |
[Forum](https://forum.cemu.info/) |
[Discord](https://discord.gg/5psYsup) |
[Reddit](https://www.reddit.com/r/cemu/) |

### Recommended configuration for RetroArcher
* Options\General settings:
  * General
    * Enable `Fullscreen menu bar`
    * Leave `MLC Path` blank
    * Leave `Game Paths` blank
  * Graphics
    * Graphics API = Vulkan
  * Audio
    * TV\Channels = Surround
* Options\Graphics packs
  * Select `Download latest community graphic packs`

### Controller configuraiton
* Add the following file to `controllerProfiles` in your cemu directory and save the file as `Moonlight.txt`
```
[General]
emulate = Wii U GamePad
api = XInput
controller = 0

[Controller]
rumble = 0
leftRange = 1
rightRange = 1
leftDeadzone = 0.25
rightDeadzone = 0.25
buttonThreshold = 0.5
1 = button_1
2 = button_2
3 = button_4
4 = button_8
5 = button_10
6 = button_20
7 = button_100000000
8 = button_800000000
9 = button_40
10 = button_80
11 = button_4000000
12 = button_8000000
13 = button_10000000
14 = button_20000000
15 = button_100
16 = button_200
17 = button_80000000
18 = button_2000000000
19 = button_1000000000
20 = button_40000000
21 = button_400000000
22 = button_10000000000
23 = button_8000000000
24 = button_200000000

```

### Game Folder Structure
Games need to be in one of two formats. The accepted file extensions are `.wud` and `.rpx`. Due to the nature of how the `.rpx` files are named RetroArcher will use the main folder name as the game name.

| Game file type | Folder structure example |
| -------------- | ------------------------ |
| .rpx           | `<rom path in agent settings>\Nintendo Wii U\<Game Name> [<Game Title ID>]\code\<rpx filename>.rpx` |
| .wud           | `<rom path in agent settings>\Nintendo Wii U\<Game Name> [<Game Title ID>]\<wud filename>.wud` |

### Exiting a Game
While in Moonlight, hold `start` for 2 seconds. This will enable mouse emulation mode. Now move your mouse to the top of the screen. Select File\Exit by pressing the button that acts as your left mouse button (Xbox One = A).

If you know of a better way to exit a game using a gamepad combo, please let our team know.
