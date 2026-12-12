# Teletect Darkroom Timer Updater

Browser installer for the Teletect Darkroom Timer firmware. Open the page in Chrome or Edge, plug the timer in over USB, choose a version and click install. Leave *Erase device* unticked to keep profiles, presets and WiFi settings.

Current firmware: `0.7.5`

Every published version is kept in `versions/<version>/`, and the page lists them newest first with their changelog entries, so an earlier one can be reinstalled if a new release breaks something. `versions.json` is the list the page is built from, `CHANGELOG.md` is the full history, and the top-level `manifest.json` always installs the newest version.

## Updating the firmware

Do not edit the files here by hand. They are generated from the firmware source in `DYM_Timer/darkroom_timer`. For each new firmware:

1. Bump `DYM_TIMER_VERSION` in `darkroom_timer/platformio.ini`.
2. Add a `## <version> - <date>` entry at the top of `darkroom_timer/CHANGELOG.md`.
3. From `darkroom_timer`, compile and add the firmware here:

   ```powershell
   python installer/build_installer.py --out "D:\Github\Darkroom Timer Updater"
   ```

4. Update the version above, then commit and push this folder.

Building a version that is already here replaces it; older versions are never removed.

## Testing locally

```powershell
python -m http.server
```

Then open `http://localhost:8000` in Chrome or Edge.
