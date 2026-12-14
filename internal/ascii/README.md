# ASCII Rendering Logic

## Purpose
Core logic that converts input text into ASCII art using a selected banner file.

## Expected files
- `render.go` — functions to load banner files and render text to ASCII output.
- `render_test.go` — unit tests covering normal cases, newlines, and unsupported characters.

## Responsibilities
- Parse banner format (8 lines per character, height 8, ASCII 32-126).
- Handle `\n` / line breaks correctly.
- Return errors for missing/corrupt banner files so handlers can respond with proper status codes.
