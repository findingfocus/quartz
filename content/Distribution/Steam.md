---
title: Steam Distribution
description: From desktop builds to a Steam store page — depots, SteamPipe, and what's different for Love2D.
---

If your [[Distribution/Desktop|Desktop]] build works, you've already done the hardest part. Steam mostly just delivers those exact same folders to players.

## Big-picture pipeline

1. **Finish desktop builds** — Windows, macOS, and Linux folders tested and ready
2. **Create your app** — pay the $100 Steam Direct fee and get your **App ID** in Steamworks
3. **Set up depots & launch options** — one depot per OS inside Steamworks
4. **Upload with SteamPipe (`steamcmd`)** — push your build folders to Steam and set a branch live
5. **Integrate Steamworks (optional)** — achievements, cloud saves, stats, etc.
6. **Store page & review** — capsule art, screenshots, trailer, then submit for Valve review

---

## Understanding IDs and Depots

Steam uses two numbers everywhere in its upload configs:

- **App ID** — your game as a whole (e.g. `1234560`)
- **Depot ID** — a folder of files for a specific OS or platform (created under **Steamworks → SteamPipe → Depots**)

A typical cross-platform Love2D setup has three depots:

| Depot | OS Setting | What goes inside |
| --- | --- | --- |
| `<WIN_DEPOT_ID>` | Windows (64-bit) | Your `MyGame_win64` folder (`mygame.exe`, DLLs) |
| `<MAC_DEPOT_ID>` | macOS | Your `MyGame.app` bundle |
| `<LINUX_DEPOT_ID>` | Linux | Your `MyGame_linux` folder (`love`, libs, `mygame.love`, `run.sh`) |

After creating your depots in Steamworks, add **Launch Options** under **Installation → General Installation** so Steam knows what to run on each OS:

- **Windows:** `mygame.exe`
- **macOS:** `MyGame.app`
- **Linux:** `run.sh`

*(Remember to click **Publish** in Steamworks after changing depots or launch options — changes don't take effect until published.)*

---

## Uploading builds with SteamPipe (`steamcmd`)

Valve's official CLI uploader is [`steamcmd`](https://developer.valvesoftware.com/wiki/SteamCMD). You point it at a tiny `.vdf` config file that tells Steam which App ID and Depot IDs to upload.

### 1. Organize your build folders

```text
steam_upload/
├── app_build.vdf
├── output/          # build logs go here
├── content_win/     # mygame.exe + DLLs
├── content_mac/     # MyGame.app
└── content_linux/   # love + libs + mygame.love + run.sh
```

### 2. Create `app_build.vdf`

Replace the placeholder IDs and paths with your own:

```vdf
"AppBuild"
{
	"AppID" "1234560"
	"Desc" "v1.0 release"
	"BuildOutput" "output"
	"ContentRoot" "."

	"Depots"
	{
		"1234561"
		{
			"FileMapping"
			{
				"LocalPath" "content_win/*"
				"DepotPath" "."
				"Recursive" "1"
			}
		}
		"1234562"
		{
			"FileMapping"
			{
				"LocalPath" "content_mac/*"
				"DepotPath" "."
				"Recursive" "1"
			}
		}
		"1234563"
		{
			"FileMapping"
			{
				"LocalPath" "content_linux/*"
				"DepotPath" "."
				"Recursive" "1"
			}
		}
	}
}
```

> [!TIP]
> Uploading with `steamcmd` does not push your build to players automatically. When you're ready to publish it, go to **Steamworks → SteamPipe → Builds**, pick a branch (`default` for players, or a test branch) in the **Set build live for branch** dropdown, and click **Preview Change → Set Build Live Now**.

### 3. Run the upload

```bash
steamcmd +login <YOUR_STEAM_USERNAME> +run_app_build /path/to/steam_upload/app_build.vdf +quit
```

If you have Steam Guard enabled, `steamcmd` will prompt you to approve the login once.

> [!NOTE]
> Valve also documents the **SteamPipe GUI** (included in the Steamworks SDK) if you prefer a graphical uploader over the command line. For official details and limits, see the [SteamPipe documentation](https://partner.steamgames.com/doc/sdk/uploading).

---

## Love2D-specific notes

- Keep `.love` inside your depot build exactly like desktop — Steam just delivers files
- **Linux launch option:** Reuse the `run.sh` launcher from the [[Distribution/Desktop#Linux|Linux desktop guide]] and point your Steamworks Linux launch option to `run.sh`. Setting `SDL_VIDEODRIVER=x11` and `LD_LIBRARY_PATH=".:${LD_LIBRARY_PATH}"` helps avoid Wayland and Steam Runtime library mismatches.
- Test the Steam overlay with `love.window` fullscreen settings; prefer borderless/resizable over exclusive fullscreen
- Cloud saves: point `love.filesystem` save dir usage at Steam Cloud paths or use `luasteam` remote storage

> [!NOTE]
> You can start with [itch.io](https://itch.io/) (free) before Steam. This is easy to share and great for playtesting.

Check out [[Demos/Tashio Tempo|Tashio Tempo]] — web demo + desktop zips + Steam release, same pipeline as above.
