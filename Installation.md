## Automated Installation:
1. Download and execute the appropriate installation script included with the latest [release](https://github.com/RetroArcher/RetroArcher.bundle/releases) or from [RetroArcher.server.installer](https://github.com/RetroArcher/RetroArcher.server.installer).
    - This method will install or update the RetroArcher.bundle folder in your Plex plug-ins folder. It will keep up to 1 backup.
    - The script will check if Python is installed. If it is not installed it will give you an opportunity to install it.
    - The script will check if Tautulli is installed. If it is not found it will give you an opportunity to install it.
2. Restart Plex Media Server

## Manual Installation:
Not recommended, but possible if you know what you are doing.

1. [[Install Python|Install Python]]
2. Install Tautulli
3. Download the [zipped bundle](https://github.com/ReenigneArcher/RetroArcher.bundle/archive/main.zip) from github
4. Extract it
5. Rename it to **RetroArcher.bundle**
6. Find the [Plex Media Server data directory](https://support.plex.tv/hc/en-us/articles/202915258-Where-is-the-Plex-Media-Server-data-directory-located)
7. Move the RetroArcher.bundle folder to the `Plug-ins` directory
 - **Windows**
8. Restart plex and test
9. If necessary change the owner and permissions of the RetroArcher.bundle and
10. Restart plex again
 - **Ubuntu**
8. Move to the folder:  `/var/<folder>/plexmediaserver/Library/Application Support/Plex Media Server/Plug-ins` where `<folder>` is "lib" or "snap"
9. Find the group number for user "plex" by command "id plex".
10. "cd" to folder in step 4 and change ownership of RetroArcher.bundle: "sudo chown plex:{gid} RetroArcher.bundle"
11. Run "sudo service plexmediaserver restart".
