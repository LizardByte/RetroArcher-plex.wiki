### RetroArch
The majority of information required for using RetroArch can be found on their website. Here is a basic map of the most important sections of their site to make things a little easier for you.

[Home Page](https://www.retroarch.com) |
[Download](https://www.retroarch.com/index.php?page=platforms) |
[FAQ](https://www.retroarch.com/index.php?page=faq) |
[Interface](https://www.retroarch.com/index.php?page=interface) |
[Cores](https://www.retroarch.com/index.php?page=cores) |
[Discord](https://discordapp.com/invite/27Xxm2h) |
[YouTube](https://www.youtube.com/channel/UC_yi-5YZEf8LnapjkP3HL8A)

### Recommended configuration for RetroArcher
* On the main menu, open `Online Updater` and select each of these items:
  * Update Core Info Files
  * Update Assets
  * Update Controller Profiles
  * Update Cheats
  * Update Databases
  * Update Overlays
  * Update Cg Shaders
  * Update GLSL Shaders
  * Core Downloader
    * Download every single core
* Settings Menu
  * Video
    * Full Screen Mode
      * Start in Fullscreen Mode = `On`
  * Input
    * Hotkeys
      * Menu Toggle Gamepad Combo = `L3 + R3` (Nvidia Shield won't pass Guide button back to host)
  * Configuration
    * Save Configuration on Quit = `Off`
    * Use Global Core Options File = TBD (leaning towards `On`)
  * Directory
    * Cache = Where ever you want the cache to be saved
    * Don't change anything else (RetroArcher needs some improvements but eventually we will handle these directories to make it possible work with multiple Plex users in a similar way to RPCS3)

### Gamepads
* Moonlight/GeForce Experience emulates an Xbox 360 controller. You may need to reconfigure your controller in RetroArch. Once you do so you can save your own `autoconfig` file.
* It would probably be preferred to always use the same gamepad. No testing has been done with RetroArcher and different gamepads yet.

### Additional Notes
* Some cores require bios files and/or firmware. Read the documentation on libretro about [BIOS](https://docs.libretro.com/library/bios/) and the core before asking for support.
* The default core in the RetroArcher settings may not be optimal for your system or even at all. There are hundreds of systems and cores, some of them I took my best guess and selecting a default core. If you feel the default should be something else please let us know.
* RetroArch is constantly updating and adding cores. If you notice cores are missing from the RetroArcher settings please let us know. There are plans to automatically generate this information based on your currently downloaded cores, but for now it's a somewhat manual process.