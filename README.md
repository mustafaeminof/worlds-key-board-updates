# World's Key Board — updates

This repository only holds the **release files** of World's Key Board
(the classroom app for smart boards and Windows laptops). The app's code is private.

- `update.json` tells the app which version is newest, what's new, where the
  files are and their **sha256** fingerprints. The app installs a file only if
  its fingerprint matches.
- Each version is a [release](../../releases) with:
  - `WorldsKeyBoard-<version>.apk` — Android smart boards
  - `WorldsKeyBoard-Setup-<version>.exe` — Windows installer
  - `WorldsKeyBoard-Windows-portable-<version>.zip` — Windows without installing

## For teachers

Open the app → a yellow **"Version … is ready"** strip appears on the home
screen → press **Update now**. You can also use **More → Check for updates**.

Boards that still run version 1.0 need one manual install of the newest APK
(version 1.0 has no updater). After that, updates come from inside the app.
