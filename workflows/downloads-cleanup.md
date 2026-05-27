# Downloads Auto-Organizer

Organizes loose files in Windows Downloads folder into categorized subfolders.

## Script
- `../scripts/organize-downloads`

## Schedule
- Runs hourly via cron in WSL
- `0 * * * * /home/jim/.local/bin/organize-downloads`

## What It Does
Moves files from `~/Downloads/` into subfolders based on extension:

| Extension | Destination |
|-----------|-------------|
| `.pdf` | `pdf/` |
| `.mp4`, `.mkv`, `.avi`, `.mov` | `videos/` |
| `.png`, `.jpg`, `.jpeg`, `.gif`, `.webp`, `.svg`, `.bmp` | `jpg_png/` |
| `.docx`, `.doc` | `docx/` |
| `.xlsx`, `.xls`, `.csv` | `excel/` |
| `.pptx`, `.ppt` | `power_point/` |
| `.drawio`, `.vsdx`, `.mdj` | `uml/` |
| `.zip`, `.rar`, `.7z`, `.tar`, `.gz`, `.bz2` | `archives/` |
| `.mp3`, `.wav`, `.flac`, `.aac`, `.ogg` | `audio/` |
| `.txt`, `.md`, `.log` | `txt/` |
| `.exe`, `.msi` | `exe/` |

## Manual Run
```bash
/home/jim/.local/bin/organize-downloads
```

## Log
- `~/.local/share/organize-downloads.log`
