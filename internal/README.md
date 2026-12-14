# Internal Packages

## Purpose
Holds Go packages used internally by the ascii-art-web application.

## Expected contents
- handlers/ — HTTP handlers and route logic.
- scii/ — ASCII-art rendering/parsing logic.

## Notes
- Keeping logic under internal/ prevents external imports and keeps main.go small.
