### RetroArcher plug-in
1. Access your Plex server at http://localhost:32400/web/index.html# or however you normally access it and log-in
2. Go to settings/agents
3. On the movies tab select `RetroArcher` and select the gear icon
4. The following settings need to be entered
    - ROMS|Fullpath of source rom directory
    - SCANNER|ADVANCED|FFMPEG|Encoder (h264_nvenc is set as default assuming most users will have an nvidia gpu)
    - LAUNCHER|Moonlight Machine UUID - (this setting will be removed in the future, but is needed for now - Issue #47)
    - LAUNCHER|Moonlight App ID (`1` unless using GeForce Experience) - (this setting will be removed in the future, but is needed for now - Issue #47)
    - LAUNCHER|Moonlight App Name (`Desktop` unless using GeForce Experience) - (this setting will be removed in the future, but is needed for now - Issue #47)
    - GAMESTREAM|GENERAL|White listed users (not working yet)
    - PLEX|Server token
      - [Finding an authentication token](https://support.plex.tv/articles/204059436-finding-an-authentication-token-x-plex-token/)
    - APPLICATION|DIRECTORY|RetroArch (the directory where your retroarch config, cores, etc. exist)
    - APPLICATION|DIRECTORY|RPCS3 (the directory where you installed RPCS3)
    - Ignore last 3 settings entirely (these are from the broken youtube service for extras  - Issue #14)
5. Click Save
6. Disable `Local Media Assets (Movies)`
