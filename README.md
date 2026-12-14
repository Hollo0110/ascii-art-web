# ASCII Art Web (Project Root)

## Purpose
Root of the Go web application that serves a GUI for the ASCII-art generator.

## Expected files / structure
- `main.go` — server entry point (register routes, start HTTP server).
- `go.mod` — Go module definition.
- `templates/` — HTML templates (required by subject).
- `banners/` — `standard.txt`, `shadow.txt`, `thinkertoy.txt`.
- `static/` — CSS/assets (for stylize).
- `internal/` — Go packages (handlers, ascii rendering).
- `Dockerfile` — container build definition (for dockerize).
- (Optional) `.dockerignore` — excludes unnecessary files from Docker build context.
- `README.md` — project description, authors, usage, implementation details (required).

## How it should work
- `GET /` serves the main page.
- `POST /ascii-art` accepts text + banner and returns the generated ASCII output.
- Correct HTTP status codes: 200, 400, 404, 500.
