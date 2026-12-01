# Studio Doctor (free beta)

A Roblox Studio plugin that scans your place for common mistakes: broken references, empty scripts, scripts placed where they never run, duplicate names and more. Click a result to select the object and read how to fix it.

Tested on five of Roblox's own templates with zero false alarms, scanning up to 40,138 objects in 0.12 s or less.

![Studio Doctor scan results](screenshot.png)

**Version 1.2.0, free beta.** It is not production-ready: it may give false alarms or miss real problems. Your feedback decides what gets fixed.

## Download and install

1. **Download** `StudioDoctor.plugin.lua` from the **v1.2.0-beta** release: https://github.com/Eli3k21/studio-doctor/releases/tag/v1.2.0-beta The full guide, `README_BETA.md`, is attached to the same release.
2. **Check the file.** Its SHA-256 must be:
   ```
   E0B6962533F090DC941A003B5D826FA574E5C6F4994E93A66973334B835A5ABC
   ```
   - On Windows (PowerShell): `Get-FileHash .\StudioDoctor.plugin.lua -Algorithm SHA256`
   - On Mac (Terminal): `shasum -a 256 StudioDoctor.plugin.lua`

   If it does not match, do not install it.
3. **Copy it** into your Studio plugins folder: **Plugins** tab → **Plugins Folder**. On Windows it is usually `%LOCALAPPDATA%\Roblox\Plugins`.
4. **Restart Studio**, then go to the **Plugins** tab → **Studio Doctor** → **Scan Project**.

## What it does NOT do

- It does not connect to the Internet.
- It does not run your scripts; it reads them as text.
- It does not create, change or delete anything in your game. It only changes the Explorer selection, a local setting if you hide a category, and a temporary folder while exporting a report, which it deletes right after.

Details are in `SECURITY_NOTES.md` (attached to the release).

## Main limitations

- It cannot see objects created while the game runs (characters, `leaderstats`, objects your scripts create). Those are reported as *"may be missing"*, and some of them may be false alarms.
- It does not follow `WaitForChild`, `FindFirstChild` or paths stored in variables.
- **Mac: not tested.** It has only been tested on Windows 11. The plugins folder path, the panel and the export have never been tried on a Mac.
- Only tested with Studio's dark theme; the light theme is not tested. The interface is in English.

## Feedback

**https://forms.gle/CzyGrRqR7QHz1EFn6**: 5–15 minutes, no required questions.

## License

Copyright © 2026. All rights reserved. This beta is free to use for testing. Please do not redistribute, modify or sell it.
