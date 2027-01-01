---
title: Desktop Distribution
description: Package your Love2D game for Windows, Mac, and Linux from one .love file.
---

One `.love` file, three wrappers. Players never have to install Love2D — you bundle it right inside the download.

## 1. Create your `.love` file

From inside your project folder:

```bash
zip -9 -r mygame.love . -x "*.git*" "*.gitignore" "*.DS_Store"
```

> [!TIP]
> The `-x "*.git*" "*.gitignore"` flags are only needed if your project is a git repo — they exclude hidden git files so your build stays small and clean. (Add `"*.DS_Store"` on macOS, or `"*.sh"` if you keep build scripts in the repo.)

---

## Windows

1. Download the 64-bit Windows build from [love2d.org](https://love2d.org/) (for 11.5: `love-11.5-win64.zip`) and unzip it.
2. Copy `mygame.love` into the `love-11.5-win64` folder, then fuse it into an `.exe`:

   **On macOS / Linux:**
   ```bash
   cat love.exe mygame.love > mygame.exe
   rm love.exe mygame.love
   ```

   **On Windows (Command Prompt):**
   ```bat
   copy /b love.exe+mygame.love mygame.exe
   ```

   *(Never redirect `cat love.exe mygame.love > love.exe` back into `love.exe` — that wipes the file before it finishes reading.)*

3. Zip the whole `love-11.5-win64` folder (with all the `.dll` files) and rename it to `MyGame_win64-v1.0.zip`.

> [!NOTE]
> If you zipped the folder with macOS Finder, remove the hidden junk files it adds:
> ```bash
> zip -d MyGame_win64-v1.0.zip "__MACOSX/*" "*/.DS_Store"
> ```

---

## macOS

1. Download the macOS build of Love2D from [love2d.org](https://love2d.org/) and unzip it.
2. Rename `love.app` to `MyGame.app`.
3. Copy `mygame.love` into `MyGame.app/Contents/Resources/` (right-click `MyGame.app` → **Show Package Contents**).
4. Open `MyGame.app/Contents/Info.plist` and make three small edits:
   - Change `CFBundleIdentifier` to your own reverse-domain name (e.g. `com.yourname.mygame`)
   - Change `CFBundleName` to `MyGame`
   - Delete the entire `UTExportedTypeDeclarations` key and its `<array>...</array>` block — this stops macOS from treating every `.love` file on a player's computer as your game.

   ```diff
     <key>CFBundleIdentifier</key>
   - <string>org.love2d.love</string>
   + <string>com.yourname.mygame</string>

     <key>CFBundleName</key>
   - <string>LÖVE</string>
   + <string>MyGame</string>

   - <key>UTExportedTypeDeclarations</key>
   - <array>
   -   ...
   - </array>
   ```

5. Zip the app with the `-y` flag so macOS framework symlinks stay intact (without `-y`, the app won't launch):

   ```bash
   zip -9 -r -y MyGame_mac-v1.0.zip MyGame.app
   ```

> [!NOTE]
> Unsigned apps trigger Gatekeeper on other Macs. Let players know they can right-click → **Open** (or allow it in System Settings → Privacy & Security).

---

## Linux

A self-contained folder using the official Love2D AppImage works on most distros without asking players to install anything.

1. Download and extract the Love2D AppImage (11.5):

   ```bash
   wget https://github.com/love2d/love/releases/download/11.5/love-11.5-x86_64.AppImage
   chmod +x love-11.5-x86_64.AppImage
   ./love-11.5-x86_64.AppImage --appimage-extract
   ```

2. Assemble your game folder:

   ```bash
   mkdir MyGame_linux-v1.0
   cp squashfs-root/bin/love MyGame_linux-v1.0/
   cp squashfs-root/lib/* MyGame_linux-v1.0/
   cp mygame.love MyGame_linux-v1.0/
   ```

   *(Quick sanity check: `ls MyGame_linux-v1.0/ | grep SDL2` should show the bundled `libSDL2` file.)*

3. Create a launcher script at `MyGame_linux-v1.0/run.sh`:

   ```bash
   #!/usr/bin/env bash
   cd "$(dirname "$0")"
   export SDL_VIDEODRIVER=x11
   export LD_LIBRARY_PATH=".:${LD_LIBRARY_PATH}"
   ./love mygame.love
   ```

   `LD_LIBRARY_PATH` tells Linux to load the libraries bundled in this folder, and `SDL_VIDEODRIVER=x11` avoids common Wayland/overlay quirks.

4. Make it executable, test it, and pack it up:

   ```bash
   chmod +x MyGame_linux-v1.0/run.sh
   ./MyGame_linux-v1.0/run.sh
   tar -czvf MyGame_linux-v1.0.tar.gz MyGame_linux-v1.0/
   ```

   *(Optional check: unpack with `tar -xzf MyGame_linux-v1.0.tar.gz` and run it once before uploading.)*

---

## Versioning with Git Tags

Version your filenames (`MyGame_win64-v1.0.zip`) and keep a changelog — just like the downloads on every [[Demos/index|demo page]]. Tagging the matching commit makes it easy to rebuild or fix an old release later.

```bash
# Tag a commit (use the latest commit, or pass a short commit hash)
git tag -a v1.0 -m "Release v1.0"
git push origin v1.0

# Pull tags on another machine
git fetch --tags

# Undo a tag if you need to re-tag
git tag -d v1.0
git push origin --delete v1.0
```

## Checklist before upload

- [ ] Tested on a separate machine if possible
- [ ] `escape` quits cleanly
- [ ] README with controls included in the archive
- [ ] Removed `UTExportedTypeDeclarations` and zipped with `-y` (macOS)
- [ ] Stripped `__MACOSX` and `.DS_Store` (if zipped on macOS)
- [ ] Marked `run.sh` executable with `chmod +x` and tested the unpacked tarball (Linux)
- [ ] Tagged the release commit in git
