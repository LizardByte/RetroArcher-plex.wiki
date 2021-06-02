## Installation:
It is recommended to install the [WebTools plugin](http://forums.plex.tv/discussion/288191/webtools-unsupported-appstore/p1).

Using the Unsupported Appstore from WebTools it is possible
to easily install, update and remove RetroArcher, without having
to go through the hassle of manually downloading, unzipping,
renaming and moving it to the correct directory each time.

After successfully installing WebTools please login and select the
"Unsupported Appstore" Module. There you can add the url manually.

⚠️ This is currently broken... I think because UAS only accepts "master" repository as the as the repo name. I have forked UAS and will test manually adding this to the repository... for now you need to do a manual installation.

## Manual Installation:
Not recommended, but possible if you know what you are doing.

1. Download the [zipped bundle](https://github.com/ReenigneArcher/RetroArcher.bundle/archive/main.zip) from github,
2. Extract it,
3. Rename it to **RetroArcher.bundle**,

### Windows
4. Find the [Plex Media Server data directory](https://support.plex.tv/hc/en-us/articles/202915258-Where-is-the-Plex-Media-Server-data-directory-located)
5. Move the RetroArcher.bundle folder to the Plug-ins directory,
6. Restart plex and test,
7. If necessary change the owner and permissions of the RetroArcher.bundle and
8. Restart plex again.

### Ubuntu
4. Move to the folder:  `/var/<folder>/plexmediaserver/Library/Application Support/Plex Media Server/Plug-ins` where `<folder>` is "lib" or "snap"
5. Find the group number for user "plex" by command "id plex".
6. "cd" to folder in step 4 and change ownership of RetroArcher.bundle: "sudo chown plex:{gid} RetroArcher.bundle"
7. Run "sudo service plexmediaserver restart".