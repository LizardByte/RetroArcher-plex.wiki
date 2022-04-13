## Prerequisites for client:

### Android
- [Moonlight](https://github.com/moonlight-stream/moonlight-android) (Required)
- Enable developer mode (Required)
  - TV-(https://developer.android.com/training/tv/start/start#run-on-a-real-device) Skip Step 1
  - Phone/Tablet-(https://developer.android.com/studio/debug/dev-options#enable)
  - Go to developer settings, enable wireless debugging
  - Select and enable `Wireless debugging`, `Wireless adb debugging`, `Network debugging` or whatever your device seems to call it
    | Device                          | Setting Name        | Notes |
    | ------------------------------- | ------------------- | ----- |
    | Google Chromecast w/ Android TV | USB debugging       | |
    | Google Pixel                    | Wireless debugging  | |
    | Nvidia Shield TV                | Network debugging   | |
    | Sony Bravia TV (w/ Android TV)  | ADB debugging       | |
    | _Help contribute to this list_  | --- | [Discord](https://discord.gg/d6MpcrbYQs) |

    No wireless debugging (or equivalent) option? Try this [website](https://jolanrensen.github.io/WebADB-tcpip/). Website is not affiliated with RetroArcher and is untested by RetroArcher team. Use at your own risk.
  - For Android 11 and newer devices, complete [[Android 11+ Pairing|Android 11+ Pairing]]
    
- [MacroDroid](https://play.google.com/store/apps/details?id=com.arlosoft.macrodroid) (Recommended for Android 11 devices and Mobile Devices)
  - Go to Templates and search for `RetroArcher ADB enabler`, please star the macro.
  - You'll need to also do the adb hack (instructions are for Windows).
    - On the client device:
      - Go to developer settings, enable wireless debugging
      - Select `Wireless debugging` (click the text)
      - For Android 11 and newer devices, complete [[Android 11+ Pairing|Android 11+ Pairing]]
      - For Android 10 and below devices, complete the following:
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
	 
### Windows
ℹ️ Currently requires Windows as server
  - On the client:  
    ⚠️ DO NOT perform these steps on the server... this is meant to be on a separate computer (client).
    - Run this in command prompt as administrator.
        ```batch
        netsh advfirewall firewall set rule group="Remote Scheduled Tasks Management" new enable=Yes
        ```
    - Install the latest version of [Moonlight PC](https://github.com/moonlight-stream/moonlight-qt/releases/latest).  
      ❗ Be sure to install to the default directory.
  - On the server:
    - Open this directory `<plex data folder location>\Plex Media Server\Plug-in Support\Data\com.github.agents.retroarcher.retroarcher\database`
    - Create a file named `secrets.json` if it doesn't exist. The content of the file is below. This process will be improved later (Issue #54)
	```json
	{
	"Plex Username Here" : {
	  "win" : {
	    "u" : "Windows client username here",
	    "p" : "Windows client password here"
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
    - Change "Plex Username Here" to your plex username (leave the quotation marks)
    - Change "Windows client username here" to your windows client username, not the windows server username (leave the quotation marks)
    - Change "Windows client password here" to your windows client password, not the windows server password (leave the quotation marks)
    - ℹ️ Only one windows credential set is allowed per Plex username. This will likely be improved later on, but for now it is a limitation.

### Xbox
❗ Moonlight UWP is considered Alpha. There are several [known issues](https://github.com/TheElixZammuto/moonlight-xbox/issues) being worked through. Please be patient.  
ℹ️ You must use the retail version of Moonlight UWP in order for RetroArcher to function with Plex.  
⚠️ Plex for Kodi UWP on Xbox is broken, you must use the official Plex App.  
- From your RetroArcher server, authorize your Microsoft account.
    ```batch
    cd /d <plex data folder location>\Plex Media Server\Plug-ins\RetroArcher.bundle\Contents\Code\retroarcher
    py -3 retroarcher.py --xbox_auth
    ```
- Enable remote services on your Xbox console(s)
- Install [Moonlight UWP](https://www.microsoft.com/store/apps/9MW1BS08ZBTH)
- Within Moonlight:
  - Add and pair your RetroArcher server as a host
  - Set your RetroArcher server to autostart
  - Set your default RetroArcher app to autostart when the host is started
