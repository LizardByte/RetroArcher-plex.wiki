### Android 11+ Pairing
After going to `developer settings` and selecting `Wifi debugging`, do the following:
- Select `Pair device with pairing code`
- On the server open command prompt/terminal and execute the following lines of code (replace the items in brackets `<>`):
  ```batch
  cd /d <plex data folder location>\Plex Media Server\Plug-ins\RetroArcher.bundle\Contents\Libraries\Modules\adbutils\binaries
  abd pair <ip address & port>
  ```
  - Input your 6 digit code from your device and press enter
