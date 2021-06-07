### My games won't appear in Plex...

 - [ ] Does `RetroArcher.bundle` exist in your [Plex data directory](https://support.plex.tv/articles/202915258-where-is-the-plex-media-server-data-directory-located/)?
 - [ ] Did you update RetroArcher to the latest release before following this flowchart?
 - [ ] Is Python installed?
 - [ ] Is the encoder selected in the RetroArcher settings compatible with your hardware (GPU/CPU)?
   | Encoder           | Comments |
   | ----------------- | -------- |
   | h264_nvenc        | [Nvidia Encoder](https://en.wikipedia.org/wiki/Nvidia_NVENC) |
   | h264_qsv          | [Intel Quick Sync](https://en.wikipedia.org/wiki/Intel_Quick_Sync_Video) |
   | h264_videotoolbox | Mac |
   | libx264           | CPU Encoding |
   | mpeg2_qsv         | [Intel Quick Sync](https://en.wikipedia.org/wiki/Intel_Quick_Sync_Video) |
   | mpeg2video        | [MPEG-2](https://en.wikipedia.org/wiki/MPEG-2) |
 - [ ] Did you scan your games using `py -3 retroarcher.py --scan`?
 - [ ] Are your ROMs in platform folders that match the documentation for [[platform folders|Platform Names]]?

### If you were able to answer yes to all of the above options, complete the following information and send it to our team. Use [Gists](https://gist.github.com).
 - **Support Code:** 001 [don't change this]
 - RetroAcher version: 
 - Python version: 
 - encoder selected: 
 - command prompt output after `py -3 retroarcher.py --scan`
 - **Logs:**
   - [[Scanner|Support 901]]