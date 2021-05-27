### Game Stream Server Desktop
1. Install Latest GeForce Experience, Open-Stream, or Sunshine
2. If using GeForce Experience:
    - Log-in
    - Under Settings/Shield enable GAMESTREAM (note: a monitor must be connected to the Nvidia GPU)
    - Click `Add`
    - Browse to and select `C:\windows\system32\mstsc.exe`
      - [Reference](https://github.com/moonlight-stream/moonlight-docs/wiki/Setup-Guide#using-moonlight-to-stream-your-entire-desktop)
    - Click `Edit` and rename to `RetroArcher`
    - Change the BoxArt if you wish (https://github.com/ReenigneArcher/RetroArcher.database/blob/main/Posters/3-4/RetroArcher/RetroArcher.png).
    - Open Moonlight on a client app
    - Long press okay on your server name and select `View Details`, make a note of the `Name` and `UUID`, select `OK`
    - Select the server and enter the pairing code on your server
    - Long press ok on the app you created using `mstsc.exe` and select `View Details`, make a note of the `Name` and `ID`, select `OK`

### Considerations
- If you have multiple monitors, it would be best to set them to duplicate.
- Using a fake monitor dongle may be beneficial if you don't have actual an actual monitor attached to your server.
- Game streaming sessions cannot be established if the workstation is locked or connected to a Remote Desktop session.
  - If you connect through RDP to manage your server. The following batch script will assist with disconnecting the session without locking the work station. It needs to be executed from the remote machine.
```batch
@echo off
for /f "skip=1 tokens=3" %%s in ('query user %USERNAME%') do (
  %windir%\System32\tscon.exe %%s /dest:console
)
```