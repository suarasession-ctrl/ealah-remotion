# EALAH opening — Remotion project

- 1920x1080, 30 fps, 6 seconds
- Single-image cinematic camera push, subtle drifting particles, light pulse and vignette
- No AI video generation or video credits are used

## Render with GitHub Actions (recommended for Android users)

1. Create a new GitHub repository.
2. Upload the contents of this folder to the repository (the `.github/workflows/render.yml` file must be included).
3. Open the repository's **Actions** tab.
4. Select **Render EALAH Opening** and press **Run workflow**. It also runs automatically when you push to the `main` branch.
5. When the run finishes, open it and download the `ealah-opening-mp4` artifact.
6. Extract the downloaded ZIP; it contains `ealah-opening.mp4`.

The workflow installs Node.js dependencies, prepares Remotion's browser, renders the MP4 on a GitHub-hosted Ubuntu runner, and uploads the result as an artifact. No AI video credits are used. GitHub account usage limits and Actions quotas may apply.

## Local Termux setup

Termux can install dependencies, but Remotion's renderer reports Android as an unsupported platform. Use GitHub Actions for rendering rather than repeatedly trying random Chromium builds in Termux.
