# Installation
## General
1. [[Install Python|Install Python]]
2. Install Tautulli
3. Find the [Plex Media Server Plug-Ins folder](https://support.plex.tv/articles/201106098-how-do-i-find-the-plug-ins-folder/)
4. Download the latest [RetroArcher.bundle-(os).zip](https://github.com/RetroArcher/RetroArcher.bundle/releases/latest) from github  
⚠️ Currently only Windows is supported. Other OSes are included in releases for Development purposes only. PRs are welcome to get these to a working state.  
5. Stop Plex Media Server and delete the old RetroArcher.bundle from the Plug-Ins folder  
ℹ️ It may be required to stop the `adb.exe` process before deleting the RetroArcher.bundle
6. Extract RetroArcher.bundle from the downloaded zip to the Plug-Ins folder
## Windows
7. Restart Plex and test
8. If necessary change the owner and permissions of the RetroArcher.bundle and
9. Restart Plex again
## Linux
7. Find the group number for user "plex" by command "id plex".
8. `cd` to the Plug-Ins folder and change ownership of RetroArcher.bundle: `sudo chown plex:{gid} RetroArcher.bundle`
9. Run `sudo service plexmediaserver restart`.

❗ You can no longer install from source as the dependencies are not included any longer.
