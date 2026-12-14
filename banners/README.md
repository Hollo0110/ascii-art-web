# Banners

## Purpose
Stores the ASCII-art banner/font files used by the web app to render user input.

## Expected files
- `standard.txt` — standard ASCII banner (required by subject).
- `shadow.txt` — shadow ASCII banner (required by subject).
- `thinkertoy.txt` — thinkertoy ASCII banner (required by subject).

## Notes
- These files are read by the ASCII rendering logic (typically from `internal/ascii`).
- The server should return a 404/500-style handled error if a banner is missing or unreadable.
