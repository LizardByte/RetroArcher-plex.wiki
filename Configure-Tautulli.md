### Tautulli settings
1. Open [Notification Agents](http://localhost:8181/settings#tabs_tabs-notification_agents) in Tautulli 
2. Add a new notification agent
    - Type: Script
    - Configuration
      - Script Folder: `<plex data folder location>\Plex Media Server\Plug-ins\RetroArcher.bundle\Contents\Code\retroarcher`
      - Script File: `.\retroarcher.py`
      - Script Timeout: `0`
      - Description: `RetroArcher`
    - Triggers
      - Playback Start
    - Conditions
      - `File` - `contains` - `com.github.agents.retroarcher.retroarcher`
    - Arguments
      - Playback Start
        ```
        --launch --user {user} --user_id {user_id} --stream_local {stream_local} --device {device} --platform {platform} --product {product} --player {player} --ip_address {ip_address} --file {file}
        ```
- Notes
  - In the future I will try to automate this with tautulli python api (Issue #48).