### Log file
How to get your retroarcher.py log to send to support

* Logs are located in your home directory and will vary slightly depending on the server operating system.
  * Windows: `%userprofile%\RetroArcher\retroarcher.log`
  * Linux: `~\RetroArcher\RetroArcher.log`
* Open your log file in a text editor. Copy and paste the contents to https://gist.github.com/ and submit.
* Send the url for the gist to support

### Plex agent logs
If the issue is with the plug-in loading into Plex, metadata, matching within Plex, or any of the other functions that Plex is responsible for we will need your agent logs which Plex writes

* Logs are located in your data directory at `<plex data directory>\Plex Media Server\Logs\PMS Plugin Logs`
* There may be up to 6 log files for RetroArcher. They will be named:
  * `com.github.agents.retroarcher.retroarcher.log`
  * `com.github.agents.retroarcher.retroarcher.log.1`
  * `com.github.agents.retroarcher.retroarcher.log.2`
  * `com.github.agents.retroarcher.retroarcher.log.3`
  * `com.github.agents.retroarcher.retroarcher.log.4`
  * `com.github.agents.retroarcher.retroarcher.log.5`
* Delete the logs and reproduce the problem. Then continue...
* Open your log file(s) in a text editor. Copy and paste the contents to https://gist.github.com/ and submit.
* Send the url for the gist to support


### Tautulli logs
In rare occasions Tautulli logs may be required. This is how to get your Tautulli logs to send to support

* Open Tautulli in your browser and log in
* Navigate to http://localhost:8181/settings#tabs-import_backups
* Select `Clear Logs` button
* Launch a game on your client and wait until the video finishes (if the emulator actually launched you will need to kill it before continuing)
* Navigate to http://localhost:8181/logs
* Copy and paste the logs to https://gist.github.com/
* Send the url for the gist to support
