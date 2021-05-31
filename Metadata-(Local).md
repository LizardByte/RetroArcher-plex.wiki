### Local Metadata
IGDB is responsible for providing 95% of the metadata used by RetroArcher. There are some things that cannot be provided by them though. One such property is theme music.

### Theme Music
RetroArcher has the ability to play theme music, provided that you provide the audio files.

1. Go to the agent settings inside of Plex.
2. Ensure the `THEMES|MUSIC|Theme music database` setting is set to `Local`
3. The `THEMES|Fullpath of source theme music directory` setting should have the path of where your media is (or will be) stored.
4. Inside this directory place the sub folder(s) named after the platform(s). See [[Platform Names|Platform Names]] for more info.
5. Inside the platform folder, place your audio files. They must be `mp3` or `m4a`.
6. Ensure the audio files are named the same as the ROM file name. You may exclude the version information from the ROM file name.

### Additional Comments
* Platform Names are not forgiving like when scanning ROMs. The platform folder names must match exactly what is listed under the RetroArcher column on [[Platform Names|Platform Names]].
* It is possible that other formats will work besides `mp3` and `m4a`, but RetroArcher has not been setup to accept these. If you would like to test other formats, please reach out to our team and we will guide you on how to do so.