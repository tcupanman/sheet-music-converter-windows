# Sheet Music Converter for Windows

Convert color sheet music PDFs to true black & white: 300 DPI, 1-bit, letter size. Files typically get **up to 97% smaller**, which frees up a lot of space in forScore on your iPad.

This is the free Windows version of the [Sheet Music Converter website](https://sheet-music-converter-u3r1.onrender.com). It runs entirely on your own computer, so there's no upload, no queue and no file-size limit.

## Download

**[⬇ Download the latest version](https://github.com/tcupanman/sheet-music-converter-windows/releases/latest)**: get `SheetMusicConverter.zip` under **Assets**.

1. Unzip it and double-click **SheetMusicConverter.exe**. There's nothing to install.
2. The first time, Windows may show **"Windows protected your PC"** because the app isn't code-signed. Click **More info → Run anyway**.

Requires 64-bit Windows 10 or 11.

## How to use it

- Drop PDFs or a whole folder onto the window, or click to choose files. You can also drop PDFs straight onto the app's icon.
- Click **Convert**. Each converted copy is saved in the same folder with `_bw` added to its name, for example `Song.pdf` → `Song_bw.pdf`.
- Your originals are never changed, and existing files are never overwritten.
- Files that are already black & white are skipped automatically.

## Command line (optional)

The download also includes **smconvert.exe**, a command-line version for batch jobs and scripts. It makes exactly the same files. Most people can ignore it.

```powershell
.\smconvert.exe "C:\Music\Choir"            # convert every PDF in a folder
.\smconvert.exe "C:\Music" -r -j 4 --json   # include subfolders, 4 at a time, JSON report
.\smconvert.exe info "Song.pdf"             # pages, author/title, already B&W or not
.\smconvert.exe --help                      # every option
```

See `Command line.txt` in the download for more.

---

This is a free community resource I built for fellow collaborative pianists and forScore users. If you find it useful, [buy me a drink](https://ko-fi.com/tcupanman)!

— Jim Wilson

<sub>Includes Ghostscript (AGPL-3.0) and other open-source components. See `THIRD-PARTY-NOTICES.txt` in the download.</sub>
