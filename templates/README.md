# Templates

## Purpose
Contains HTML templates rendered by the Go HTTP server (Go `html/template`).

## Expected files
- `index.html` — main page (GET `/`) with text input, banner selector (radio/select), and submit button.
- (Optional) `result.html` or a section/partial used to display the generated ASCII art.
- (Optional) `error.html` — user-friendly error page for 404/400/500 responses.

## Notes
- Subject requires templates to be in the project root `templates` directory.
- Templates should display server-provided data (input text, selected banner, result, errors).
