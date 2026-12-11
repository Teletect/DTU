# Teletect Darkroom Timer Updater

Browser installer for the Teletect Darkroom Timer firmware. Open the page in Chrome or Edge, plug the timer in over USB, and click install. Leave *Erase device* unticked to keep profiles, presets and WiFi settings.

Current firmware: `0.7.4`

## Updating the firmware

Do not edit the files here by hand. They are generated from the firmware source in `DYM_Timer/darkroom_timer`. For each new firmware:

1. Bump `DYM_TIMER_VERSION` in `darkroom_timer/platformio.ini`.
2. From `darkroom_timer`, compile and copy the firmware here:

   ```powershell
   python installer/build_installer.py --out "D:\Github\Darkroom Timer Updater"
   ```

3. Update the version above, then commit and push this folder.

## Testing locally

```powershell
python -m http.server
```

Then open `http://localhost:8000` in Chrome or Edge.
