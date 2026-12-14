# HTTP Handlers

## Purpose
Go code for HTTP endpoints and request/response handling.

## Expected files
- `home.go` (or `handlers.go`) — handler for `GET /` (renders the main page).
- `ascii_art.go` — handler for `POST /ascii-art` (reads form data, generates art, renders result).
- (Optional) `errors.go` — helpers for 400/404/500 responses.
- `*_test.go` — unit tests for handlers (recommended by subject/audit).

## Responsibilities
- Validate input (text, banner selection).
- Return correct HTTP status codes (200, 400, 404, 500).
- Use only Go standard library packages.
