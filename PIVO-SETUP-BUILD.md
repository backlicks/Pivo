# PIVO Windows installer

The Tauri launcher is configured to produce a Windows NSIS installer named for PIVO.

## Installer settings
- Product/window name: PIVO
- Target: Windows NSIS installer (`.exe`)
- Install scope: current Windows user (no administrator prompt normally required)
- Installer languages: Russian and English (language selector hidden; NSIS uses its default language selection)
- Start Menu folder: PIVO
- Existing Tauri application identifier is intentionally retained as `app.skuza.vodka` to avoid changing the existing application-data directory.

## Build on GitHub Actions
1. Push this project to a GitHub repository.
2. Open **Actions** in that repository.
3. Select **Build PIVO Windows installer**.
4. Click **Run workflow** and wait for the Windows job to finish.
5. Download the `PIVO-Setup-Windows` artifact from the completed run. It contains the generated installer `.exe`.

The workflow is manual (`workflow_dispatch`) and does not publish releases or upload anything publicly.
