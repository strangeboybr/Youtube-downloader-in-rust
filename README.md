# Youtube-downloader-in-rust
downloader of videos and audios only from youtube made in rust, only works on windows!
YouTube Downloader (Rust version) — Windows
==============================================

HOW TO USE
----------
1. Extract this entire zip file into a folder (do not run it from inside the zip).
2. Double-click "YouTube Downloader.exe".
3. Paste the video or playlist URL into the field at the top and click
   "Download" (or press Enter). The video will be added to the queue with its
   thumbnail, title, and progress bar, and the download will start automatically.
4. You can paste another URL while a download is in progress: it will wait
   in the queue. A playlist becomes one queue item per video.

The "Maximum quality" button in the top-right corner reapplies the maximum
quality preset (MKV in video mode, Original in audio-only mode). It lights up
when the preset is already applied.

When you open it for the first time, Windows SmartScreen may warn that the
program is unsigned: click "More info" and then "Run anyway".

IMPORTANT
---------
You need a few things to make it work. You need to create a subfolder in the
folder where the .exe is located and put the following apps (.exe files only)
in it: "ffmpeg", "yt-dlp", and "deno". Name the folder "tools".

FORMATS
-------
Video: MKV (default, maximum quality without re-encoding), MP4, MOV, AVI.
Audio: Original (default, no conversion), MP3 320 kbps, WAV,
AAC 320 kbps (.m4a).

COMMAND LINE (optional)
-----------------------
"YouTube Downloader.exe" "https://www.youtube.com/watch?v=..."
"YouTube Downloader.exe" --audio "https://www.youtube.com/playlist?list=..."
"YouTube Downloader.exe" --help   (shows all options)

NOTES
-----
- Maximum quality depends on what YouTube offers for each video.
- Private, age-restricted, or login-required videos may not download.
- Only download content that you have the right to download, respecting
  YouTube's terms and copyright laws.
- If downloads suddenly start failing, download the latest version of
  yt-dlp.exe and replace the file in tools\ (YouTube changes frequently).
