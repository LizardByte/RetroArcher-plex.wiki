### Prerequisites for client:
- Android:
  - [Moonlight](https://github.com/moonlight-stream/moonlight-android)
  - Enable developer mode
    - TV-(https://developer.android.com/training/tv/start/start#run-on-a-real-device) Skip Step 1
    - Phone/Tablet-(https://developer.android.com/studio/debug/dev-options#enable)
  - [MacroDroid](https://play.google.com/store/apps/details?id=com.arlosoft.macrodroid) (Recommended for Android 11 devices and Mobile Devices)
    - Go to Templates and search for `RetroArcher ADB enabler`, please star the macro.
    - You'll need to also do the adb hack (instructions are for Windows).
      - On the client device:
        - Go to developer settings, enable wireless debugging
        - Select `Wireless debugging` (click the text)
        - Android 11+:
          - Select `Pair device with pairing code`
          - On the server open command prompt/terminal and execute the following lines of code (replace the items in brackets `<>`):
            ```batch
            cd /d <plex data folder location>\Plex Media Server\Plug-ins\RetroArcher.bundle\Contents\Libraries\Modules\adbutils\binaries
            abd pair <ip address & port>
            ```
            - Input your 6 digit code from your device and press enter
        - Android 10-:
          - On the server open command prompt/terminal and execute the following lines of code (replace the items in brackets `<>`):
            ```batch
            cd /d <plex data folder location>\Plex Media Server\Plug-ins\RetroArcher.bundle\Contents\Libraries\Modules\adbutils\binaries
            abd connect <ip address & port>
            ```
        - Android (all versions)
          ```batch
          adb shell pm grant com.arlosoft.macrodroid android.permission.WRITE_SECURE_SETTINGS
          ```
    - Tasker can probably do the same as MacroDroid... don't have the instructions yet
	 
  - Windows (currently requires Windows as server):
    - One of these 2:
      - [RetroArcher.client.windows](https://github.com/ReenigneArcher/RetroArcher.client.windows)
      - [Moonlight-qt](https://github.com/moonlight-stream/moonlight-qt/releases)
        - Install to default location
        - Run this from command prompt as admin:
          ```batch
          netsh advfirewall firewall set rule group="Remote Scheduled Tasks Management" new enable=Yes
          ```
    - On the server:
      - Open this directory `<plex data folder location>\Plex Media Server\Plug-in Support\Data\com.github.agents.retroarcher.retroarcher\database`
      - Create a file named `secrets.json` if it doesn't exist. The content of the file is below. This process will be improved later (Issue #54)

	```json
	{
	"Plex Username Here" : {
	  "win" : {
	    "u" : "Windows username here",
	    "p" : "Windows password here"
	    },
	  "linux" : {
	    "u" : "",
	    "p" : ""
	    },
	  "mac" : {
	    "u" : "",
	    "p" : ""
	    }
	  }
	}
	```
