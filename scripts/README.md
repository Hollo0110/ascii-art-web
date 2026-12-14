# Scripts

## Purpose
Helper scripts for building/running the project (especially for the Dockerize extension).

## Expected files
- `build-image.sh` / `build-image.ps1` — builds the Docker image.
- `run-container.sh` / `run-container.ps1` — runs the container with port mapping.
- (Optional) `clean.sh` / `clean.ps1` — removes unused Docker objects/containers/images.

## Notes
- Scripts are optional but recommended by the audit ("script to build the images and containers").
- Keep scripts simple and document usage in the root `README.md`.
