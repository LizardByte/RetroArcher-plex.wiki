## Automated Installation:
1. Find the [Plex Media Server data directory](https://support.plex.tv/hc/en-us/articles/202915258-Where-is-the-Plex-Media-Server-data-directory-located)
2. Place the appropriate installation script from [RetroArcher.server.installer](https://github.com/RetroArcher/RetroArcher.server.installer) in your `Plug-ins` directory and execute the script.

## Manual Installation:
Not recommended, but possible if you know what you are doing.

1. Download the [zipped bundle](https://github.com/ReenigneArcher/RetroArcher.bundle/archive/main.zip) from github,
2. Extract it,
3. Rename it to **RetroArcher.bundle**,
4. Find the [Plex Media Server data directory](https://support.plex.tv/hc/en-us/articles/202915258-Where-is-the-Plex-Media-Server-data-directory-located)
5. Move the RetroArcher.bundle folder to the `Plug-ins` directory,
 - **Windows**
6. Restart plex and test,
7. If necessary change the owner and permissions of the RetroArcher.bundle and
8. Restart plex again.
 - **Ubuntu**
6. Move to the folder:  `/var/<folder>/plexmediaserver/Library/Application Support/Plex Media Server/Plug-ins` where `<folder>` is "lib" or "snap"
7. Find the group number for user "plex" by command "id plex".
8. "cd" to folder in step 4 and change ownership of RetroArcher.bundle: "sudo chown plex:{gid} RetroArcher.bundle"
9. Run "sudo service plexmediaserver restart".
