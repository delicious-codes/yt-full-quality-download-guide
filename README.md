# YouTube Full-Quality Download & MP4 Guide (yt-dlp + FFmpeg)

A quick reference guide for downloading highest-quality YouTube videos and converting them to high-compatibility `.mp4` files using PowerShell or Terminal.

> **Prerequisites:** Make sure both `yt-dlp` and `FFmpeg` are installed on your PC. Open PowerShell (or right-click inside your target folder → **"Open in Terminal"**) to run these commands.

---

## 1. Download WebM & Convert to MP4

**Step 1:** Navigate to the folder where you want the video saved (e.g., `D:` drive or `Downloads`):
```powershell
D:
# or:
cd ~\Downloads
```

**Step 2:** Download the highest quality video + audio (usually saves as `.webm`):
```powershell
yt-dlp "PASTE_YOUTUBE_URL_HERE"
```

**Step 3:** Convert the downloaded `.webm` into a high-compatibility `.mp4`:
```powershell
ffmpeg -i "INPUT_FILENAME.webm" -c:v libx264 -crf 18 -preset slow -c:a aac -b:a 192k "OUTPUT_FILENAME.mp4"
```

**Tips:**
* Type the first few letters of the filename inside quotes and press **TAB** to auto-complete it.
* Change `-crf 18` to `-crf 23` if you want a smaller file size instead of 1+ GB.
* Add `-vf "scale=-2:1080"` before `-c:v` if you want a smaller 1080p file for Instagram Reels.

---

## 2. Faster Shortcut (Direct MP4 Download)

Use this single command to download and merge directly into an `.mp4` in one step:
```powershell
yt-dlp -f "bv*[ext=mp4]+ba[ext=m4a]/b[ext=mp4]" --merge-output-format mp4 "PASTE_YOUTUBE_URL_HERE"
```

---

## 3. Maintenance

If YouTube updates and downloads start failing, update `yt-dlp` to the latest version:
```powershell
yt-dlp -U
```

---

## Credits & Acknowledgements

* **[yt-dlp](https://github.com/yt-dlp/yt-dlp)** — The open-source command-line video downloader powering these commands.
* **[FFmpeg](https://ffmpeg.org/)** — The multimedia framework used for video/audio encoding, conversion, and merging.
* **Guide compiled by:** [Yash (@delicious-codes)](https://github.com/delicious-codes)
